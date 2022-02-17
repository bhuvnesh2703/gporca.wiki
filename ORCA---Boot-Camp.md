# Setting up your development environment

### Clone the Greenplum Repository

```bash
mkdir ~/workspace
cd ~/workspace
git clone git@github.com:greenplum-db/gpdb
```

### Create a fork for Greenplum Repository

* Refer [How to fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
* Every developer
  * Works on their own fork of Greenplum Repository
  * Creates branch on their own fork
  * Pushes to their own branch
  * Creates a PR against `greenplum-db/gpdb` for review
  * After PR is approved, merges the code to `greenplum-db/gpdb`

### Add the remote to your repo

```bash
cd ~/workspace/gpdb
git remote add <some-name> git@github.com:<your-github-userid>/gpdb
# Verify the remote to your repo has been added
git remote -v
```

### Setup your GitHub SSH keys

Refer [Check for existing SSH Keys](https://docs.github.com/en/enterprise-server@3.0/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys)

### Install dependencies for your operating systems

* [macOS](https://github.com/greenplum-db/gpdb/blob/master/README.macOS.md)
* [Linux Distributions](https://github.com/greenplum-db/gpdb/blob/master/README.Linux.md)

### Configure, Compiling and Installing Greenplum Binaries

* Configure

  Note: `--prefix` determines where the Greenplum binaries will be installed, so please ensure you have write permission
  on the directory provided.
  There may be errors due to missing libraries during the below steps, please keep a note of them. It will help if you can raise
  a PR to update the dependencies section to include the libraries into the installation scripts.

  ```bash
  # To enable debug and assert symbols: (If you want to attach to the database processes and step through the code)
  cd ~/workspace/gpdb
  export CFLAGS="-fno-omit-frame-pointer -O0 -pthread -g -g3 $CFLAGS"
  ./configure --with-perl --with-python --prefix=/usr/local/gpdb --without-zstd --disable-gpfdist --disable-gpcloud --enable-debug --enable-cassert 
  ```

  OR

  ```bash
  # To build with standard optimization
  cd ~/workspace/gpdb
  unset CFLAGS
  ./configure --with-perl --with-python --prefix=/usr/local/gpdb --without-zstd --disable-gpfdist --disable-gpcloud
  ```
* Compile and Install

  Setup an alias to `gmake` if it doesn't exist

  ```bash
  gmake --version
  alias gmake=`which make`
  ```

  ```bash
  cd ~/workspace/gpdb
  # For bear 2.x use: 
  bear --append gmake -s -j8 install --output-sync
  # For bear 3.x use:
  bear --append -- gmake -s -j8 install --output-sync
  ```
* After the successful completion of the above commands, you should see a compile_commands.json file in the ~/workspace/gpdb directory

```bash
ls ~/workspace/gpdb/compile_commands.json
```

### (Optional) Set up an IDE of your choice. The below lists the steps to set up CLion

* [Download and Install CLion for your Operating System](https://www.jetbrains.com/clion/download)
* Start CLion
* (Instead of New Project) Navigate and open the file `compile_commands.json` created in previous step to import the Greenplum
  Project. It will start importing the project and index it, check the bottom of CLion window it should show the progress.
* Search Google for CLion Reference Card for command shortcut

### Now let's create a Greenplum Database cluster

* Refer [gpdemo README for details](https://github.com/greenplum-db/gpdb/tree/master/gpAux/gpdemo)

```bash
cd ~/workspace/gpAux/gpdemo
# Source the Greenplum Environment Variables
source /usr/local/gpdb/greenplum_path.sh
# create the cluster with the default configuration as specfied in the Makefile
make cluster
# Source the Greenplum demo cluster environment
source ~/workspace/gpdb/gpAux/gpdemo/gpdemo-env.sh
```

### Connect to the cluster and verify if it works

```sql
psql
bchaudhary=# SELECT 1;
?column?
----------
        1
```

### Connect to the Greenplum Database backend using IDE and use a breakpoint

* Get the Process Id of the backend

```sql
SELECT pg_backend_pid();
pg_backend_pid
----------------
19214
```

* On CLion, go to: `Run->Attach to Process`, and enter the process id identified above.

[[images/ConnectBackendPidCLion.png]]

* Navigate to function `standard_planner` and set a breakpoint by clicking on a code line at the area indicated below
  (CLion macOS shortcut for searching symbol: Option + Command + O)

[[images/BreakPointEnabledExample.png]]

* Run a query on the database terminal, it should hit the breakpoint set at CLion and the SQL session will wait

```sql
SELECT 1;
```

* You should see something similar on your CLion. Additionally, you can go to the LLDB tab and use LLDB commands
  to print variables etc. Try `p optimizer`

[[images/BackendConnectedBreakpointExample.png]]

Now, you are all set to explore!

---

# What is ORCA?

* ORCA is an SQL Query Optimizer
  * Generates one or more query plan alternatives to execute the query
* Based on Cascade Optimization Framework, a top-down optimization
  * Start with the final outcome that you want, and then work down the tree to find the optimal plan that gets you the goal
* Greenplum Database has 2 query optimizers and user can choose either of the optimizer
  1) Legacy planner (inherited from Postgres, with enhancement to make the plan suitable for MPP)
  2) ORCA (Built specifically for Greenplum)
* Chooses the plan with best (cheapest) cost

# What is a Query Plan?

* Sequence of operation which will be performed to retrieve the query results
* Adding EXPLAIN keyword before the query and executing it, will show the Query Plan
* EXPLAIN framework prints the PLANNED STATEMENT in a user-friendly output
* EXPLAIN will not run the query, but will only show the plan.
* The below query plan indicates 2 operation
  * Step 1) Seq Scan --> The Table foo will be scanned on all the Segments
  * Step 2) Gather Motion --> All the scanned data in Step 1 will be Gathered at Master

```sql
EXPLAIN SELECT * FROM foo;
                                  QUERY PLAN
-------------------------------------------------------------------------------
 Gather Motion 2:1  (slice1; segments: 2)  (cost=0.00..431.00 rows=2 width=12)
   ->  Seq Scan on foo  (cost=0.00..431.00 rows=1 width=12)
```

## Understanding EXPLAIN Plan example above

[[images/ExplainPlanAnnotated.png]]
[[images/BlockDiagramExplainPlanAnnotated.png]]

## Read More on EXPLAIN

https://www.postgresql.org/docs/current/using-explain.html

# Exercise:

1. Run a query using ORCA and Legacy planner, spot out differences between the plan
2. Find out in which file enum T_SeqScan defined
3. What are the other enums which has Scan in them (T_xxxxScan) in Plan nodes
4. Try out few setups and queries which uses Index Scan, Bitmap Scan, External Scan, etc.
5. What is the difference between EXPLAIN and EXPLAIN ANALYZE

# What is a high level flow for a query?

[[images/QueryParsingRewritePlanningExecution.png]]

## Read More on Parsing, Rewrite, Planning and Execution

https://www.postgresql.org/docs/current/query-path.html

# How to use ORCA on Greenplum?

```sql
--- Login to the database
02:13 $ psql
Pager usage is off.
Timing is on.
psql (9.4.26)
Type "help" for help.

--- Create any table
CREATE TABLE foo (id int, name text) DISTRIBUTED RANDOMLY;

-- Set the configuration parameter OPTIMIZER to enable / disable use of ORCA
-- optimizer = on; enable ORCA
-- optimizer = off; disable ORCA
-- When ORCA is enabled, if ORCA fails to evaluate a plan, the query will then be sent to Legacy Planner

SET OPTIMIZER=on;

--- **** Pivotal Optimizer (GPORCA) **** indicates that the plan is generated by ORCA
EXPLAIN SELECT * FROM foo;
                                  QUERY PLAN
-------------------------------------------------------------------------------
 Gather Motion 2:1  (slice1; segments: 2)  (cost=0.00..431.00 rows=2 width=12)
   ->  Seq Scan on foo  (cost=0.00..431.00 rows=1 width=12)
 Optimizer: Pivotal Optimizer (GPORCA)

SET OPTIMIZER=off;

--- **** Postgres query optimizer **** indicates that the plan is generated by Legacy Planner
EXPLAIN SELECT * FROM foo;
                                    QUERY PLAN
-----------------------------------------------------------------------------------
 Gather Motion 2:1  (slice1; segments: 2)  (cost=0.00..596.00 rows=49600 width=36)
   ->  Seq Scan on foo  (cost=0.00..596.00 rows=24800 width=36)
 Optimizer: Postgres query optimizer
```

# What is fallback?

* In cases where ORCA is not able to generate a plan, it may fall back to Legacy Planner to generate a plan.

```sql
--- ORCA is enabled
SHOW OPTIMIZER;
 optimizer
-----------
on

--- Set configuration parameter to see fallback messages (if any)
SET optimizer_trace_fallback=on;

--- **** Optimizer: Postgres query optimizer **** indicates that the plan is generated by Legacy Planner
--- even though ORCA is enabled.
EXPLAIN SELECT * FROM pg_class;
INFO:  GPORCA failed to produce a plan, falling back to planner
DETAIL:  Feature not supported: Queries on master-only tables
                         QUERY PLAN
-------------------------------------------------------------
 Seq Scan on pg_class  (cost=0.00..11.37 rows=437 width=202)
 Optimizer: Postgres query optimizer
```

# Where does Query Parsing and Planning occur?

* Query Parsing and Planning occurs at Greenplum Master (QD, i.e. Query Dispatcher)
  * SQL submitted to **Master** Node
  * **Master** validates SQL and parses query
  * Plan is produced at **Master** by ORCA or Legacy Planner
  * **Master** Node obtains metadata from Catalog and annotates the query plan with metadata that segments need for execution

# Who informs the Segments about the Query Plan?

* **Master** dispatches the plan to the Greenplum Segments (QE, i.e. Query Executor).
* All QE run the same plan.

# Diagrammatic Query Flow showing Parsing, Query Optimization, Query Dispatch & Query Execution

[[images/QueryParserImage_QueryFlow.png]]

[[images/QueryOptimizerImage_QueryFlow.png]]

[[images/QueryDispatcherImage_QueryFlow.png]]

[[images/QueryExecutorImage_QueryFlow.png]]

# 

```sql
CREATE TABLE FOO (empName text, empId int) DISTRIBUTED BY (empName);
```

```sql
SELECT * FROM FOO;
```


| Parse Tree      | Rewritten Parse Tree | XML |
| :----------- | :----------- | :------------------ |
| {QUERY</br> <br>&nbsp;&nbsp;:commandType 1 </br> <br>&nbsp;&nbsp;:querySource 0</br> <br>&nbsp;&nbsp;:canSetTag true</br> <br>&nbsp;&nbsp;:utilityStmt <></br> <br>&nbsp;&nbsp;:resultRelation 0</br> <br>&nbsp;&nbsp;:hasAggs false</br> <br>&nbsp;&nbsp;:hasWindowFuncs false</br> <br>&nbsp;&nbsp;:hasSubLinks false</br> <br>&nbsp;&nbsp;:hasDynamicFunctions false</br> <br>&nbsp;&nbsp;:hasFuncsWithExecRestrictions false</br> <br>&nbsp;&nbsp;:hasDistinctOn false</br> <br>&nbsp;&nbsp;:hasRecursive false</br> <br>&nbsp;&nbsp;:hasModifyingCTE false</br> <br>&nbsp;&nbsp;:hasForUpdate false</br> <br>&nbsp;&nbsp;:cteList <></br> <br>&nbsp;&nbsp;:rtable (</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;{RTE</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:alias <></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:eref</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{ALIAS</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:aliasname foo</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:colnames ("empname" "empid")</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:rtekind 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:relid 124170</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:relkind r</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:lateral false</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:inh true</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:inFromCl true</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:requiredPerms 2</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:checkAsUser 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:selectedCols (b 10 11)</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:modifiedCols (b)</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:forceDistRandom false</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:securityQuals <></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;)</br> <br>&nbsp;&nbsp;:jointree</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;{FROMEXPR</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:fromlist (</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{RANGETBLREF</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:rtindex 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;)</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:quals <></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;:targetList (</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;{TARGETENTRY</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:expr</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{VAR</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varno 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varattno 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:vartype 25</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:vartypmod -1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varcollid 100</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varlevelsup 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varnoold 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varoattno 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:location 7</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resno 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resname empname</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:ressortgroupref 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resorigtbl 124170</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resorigcol 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resjunk false</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;{TARGETENTRY</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:expr</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{VAR</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varno 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varattno 2</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:vartype 23</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:vartypmod -1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varcollid 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varlevelsup 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varnoold 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varoattno 2</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:location 7</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resno 2</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resname empid</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:ressortgroupref 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resorigtbl 124170</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resorigcol 2</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resjunk false</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;)</br> <br>&nbsp;&nbsp;:withCheckOptions <></br> <br>&nbsp;&nbsp;:returningList <></br> <br>&nbsp;&nbsp;:groupClause <></br> <br>&nbsp;&nbsp;:havingQual <></br> <br>&nbsp;&nbsp;:windowClause <></br> <br>&nbsp;&nbsp;:distinctClause <></br> <br>&nbsp;&nbsp;:sortClause <></br> <br>&nbsp;&nbsp;:scatterClause <></br> <br>&nbsp;&nbsp;:isTableValueSelect false</br> <br>&nbsp;&nbsp;:limitOffset <></br> <br>&nbsp;&nbsp;:limitCount <></br> <br>&nbsp;&nbsp;:rowMarks <></br> <br>&nbsp;&nbsp;:setOperations <></br> <br>&nbsp;&nbsp;:constraintDeps <></br> <br>&nbsp;&nbsp;:parentStmtType false</br> <br>&nbsp;&nbsp;}</br> | ({QUERY</br> <br>&nbsp;&nbsp;:commandType 1 </br> <br>&nbsp;&nbsp;:querySource 0</br> <br>&nbsp;&nbsp;:canSetTag true</br> <br>&nbsp;&nbsp;:utilityStmt <></br> <br>&nbsp;&nbsp;:resultRelation 0</br> <br>&nbsp;&nbsp;:hasAggs false</br> <br>&nbsp;&nbsp;:hasWindowFuncs false</br> <br>&nbsp;&nbsp;:hasSubLinks false</br> <br>&nbsp;&nbsp;:hasDynamicFunctions false</br> <br>&nbsp;&nbsp;:hasFuncsWithExecRestrictions false</br> <br>&nbsp;&nbsp;:hasDistinctOn false</br> <br>&nbsp;&nbsp;:hasRecursive false</br> <br>&nbsp;&nbsp;:hasModifyingCTE false</br> <br>&nbsp;&nbsp;:hasForUpdate false</br> <br>&nbsp;&nbsp;:cteList <></br> <br>&nbsp;&nbsp;:rtable (</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;{RTE</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:alias <></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:eref</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{ALIAS</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:aliasname foo</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:colnames ("empname" "empid")</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:rtekind 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:relid 124170</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:relkind r</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:lateral false</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:inh true</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:inFromCl true</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:requiredPerms 2</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:checkAsUser 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:selectedCols (b 10 11)</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:modifiedCols (b)</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:forceDistRandom false</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:securityQuals <></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;)</br> <br>&nbsp;&nbsp;:jointree</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;{FROMEXPR</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:fromlist (</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{RANGETBLREF</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:rtindex 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;)</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:quals <></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;:targetList (</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;{TARGETENTRY</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:expr</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{VAR</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varno 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varattno 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:vartype 25</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:vartypmod -1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varcollid 100</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varlevelsup 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varnoold 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varoattno 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:location 7</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resno 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resname empname</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:ressortgroupref 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resorigtbl 124170</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resorigcol 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resjunk false</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;{TARGETENTRY</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:expr</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{VAR</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varno 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varattno 2</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:vartype 23</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:vartypmod -1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varcollid 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varlevelsup 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varnoold 1</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:varoattno 2</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:location 7</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resno 2</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resname empid</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:ressortgroupref 0</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resorigtbl 124170</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resorigcol 2</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;:resjunk false</br> <br>&nbsp;&nbsp;&nbsp;&nbsp;}</br> <br>&nbsp;&nbsp;)</br> <br>&nbsp;&nbsp;:withCheckOptions <></br> <br>&nbsp;&nbsp;:returningList <></br> <br>&nbsp;&nbsp;:groupClause <></br> <br>&nbsp;&nbsp;:havingQual <></br> <br>&nbsp;&nbsp;:windowClause <></br> <br>&nbsp;&nbsp;:distinctClause <></br> <br>&nbsp;&nbsp;:sortClause <></br> <br>&nbsp;&nbsp;:scatterClause <></br> <br>&nbsp;&nbsp;:isTableValueSelect false</br> <br>&nbsp;&nbsp;:limitOffset <></br> <br>&nbsp;&nbsp;:limitCount <></br> <br>&nbsp;&nbsp;:rowMarks <></br> <br>&nbsp;&nbsp;:setOperations <></br> <br>&nbsp;&nbsp;:constraintDeps <></br> <br>&nbsp;&nbsp;:parentStmtType false</br> <br>&nbsp;&nbsp;})</br>  |    &lt;dxl:Query></br> <br>&nbsp;&lt;dxl:OutputColumns></br> <br>&nbsp;&nbsp;&lt;dxl:Ident ColId="1" ColName="empname" TypeMdid="0.25.1.0"/></br> <br>&nbsp;&nbsp;&lt;dxl:Ident ColId="2" ColName="empid" TypeMdid="0.23.1.0"/></br> <br>&nbsp;&lt;/dxl:OutputColumns></br> <br>&nbsp;&lt;dxl:CTEList/></br> <br>&nbsp;&lt;dxl:LogicalGet></br> <br>&nbsp;&nbsp;&lt;dxl:TableDescriptor Mdid="0.124170.1.0" TableName="foo"></br> <br>&nbsp;&nbsp;&nbsp;&lt;dxl:Columns></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&lt;dxl:Column ColId="1" Attno="1" ColName="empname" TypeMdid="0.25.1.0" ColWidth="8"/></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&lt;dxl:Column ColId="2" Attno="2" ColName="empid" TypeMdid="0.23.1.0" ColWidth="4"/></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&lt;dxl:Column ColId="3" Attno="-1" ColName="ctid" TypeMdid="0.27.1.0" ColWidth="6"/></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&lt;dxl:Column ColId="4" Attno="-3" ColName="xmin" TypeMdid="0.28.1.0" ColWidth="4"/></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&lt;dxl:Column ColId="5" Attno="-4" ColName="cmin" TypeMdid="0.29.1.0" ColWidth="4"/></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&lt;dxl:Column ColId="6" Attno="-5" ColName="xmax" TypeMdid="0.28.1.0" ColWidth="4"/></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&lt;dxl:Column ColId="7" Attno="-6" ColName="cmax" TypeMdid="0.29.1.0" ColWidth="4"/></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&lt;dxl:Column ColId="8" Attno="-7" ColName="tableoid" TypeMdid="0.26.1.0" ColWidth="4"/></br> <br>&nbsp;&nbsp;&nbsp;&nbsp;&lt;dxl:Column ColId="9" Attno="-8" ColName="gp_segment_id" TypeMdid="0.23.1.0" ColWidth="4"/></br> <br>&nbsp;&nbsp;&nbsp;&lt;/dxl:Columns></br> <br>&nbsp;&nbsp;&lt;/dxl:TableDescriptor></br> <br>&nbsp;&lt;/dxl:LogicalGet></br> <br>&lt;/dxl:Query></br>


|