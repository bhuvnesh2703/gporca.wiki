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
CREATE TABLE BAR (empName text, empLocation text) DISTRIBTUED RANDOMLY;
```

```sql
EXPLAIN SELECT * FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName;
```


| Parse Tree      | Rewritten Parse Tree
| :----------- | :----------- |
|<pre>parse tree:<br> DETAIL:     {QUERY<br> :commandType 1<br> :querySource 0<br> :canSetTag true<br> :utilityStmt <><br> :resultRelation 0<br> :hasAggs false<br> :hasWindowFuncs false<br> :hasSubLinks false<br> :hasDynamicFunctions false<br> :hasFuncsWithExecRestrictions false<br> :hasDistinctOn false<br> :hasRecursive false<br> :hasModifyingCTE false<br> :hasForUpdate false<br> :cteList <><br> :rtable (<br> {RTE<br> :alias <><br> :eref<br> {ALIAS<br> :aliasname foo<br> :colnames ("empname" "empid")<br> }<br> :rtekind 0<br> :relid 124170<br> :relkind r<br> :lateral false<br> :inh true<br> :inFromCl true<br> :requiredPerms 2<br> :checkAsUser 0<br> :selectedCols (b 10 11)<br> :modifiedCols (b)<br> :forceDistRandom false<br> :securityQuals <><br> }<br> {RTE<br> :alias <><br> :eref<br> {ALIAS<br> :aliasname bar<br> :colnames ("empname" "emplocation")<br> }<br> :rtekind 0<br> :relid 124176<br> :relkind r<br> :lateral false<br> :inh true<br> :inFromCl true<br> :requiredPerms 2<br> :checkAsUser 0<br> :selectedCols (b 10 11)<br> :modifiedCols (b)<br> :forceDistRandom false<br> :securityQuals <><br> }<br> {RTE<br> :alias <><br> :eref<br> {ALIAS<br> :aliasname unnamed_join<br> :colnames ("empname" "empid" "empname" "emplocation")<br> }<br> :rtekind 2<br> :jointype 0<br> :joinaliasvars (<br> {VAR<br> :varno 1<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 1<br> :location -1<br> }<br> {VAR<br> :varno 1<br> :varattno 2<br> :vartype 23<br> :vartypmod -1<br> :varcollid 0<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 2<br> :location -1<br> }<br> {VAR<br> :varno 2<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 1<br> :location -1<br> }<br> {VAR<br> :varno 2<br> :varattno 2<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 2<br> :location -1<br> }<br>)<br> :lateral false<br> :inh false<br> :inFromCl true<br> :requiredPerms 2<br> :checkAsUser 0<br> :selectedCols (b)<br> :modifiedCols (b)<br> :forceDistRandom false<br> :securityQuals <><br> }<br>)<br> :jointree<br> {FROMEXPR<br> :fromlist (<br> {JOINEXPR<br> :jointype 0<br> :isNatural false<br> :larg<br> {RANGETBLREF<br> :rtindex 1<br> }<br> :rarg<br> {RANGETBLREF<br> :rtindex 2<br> }<br> :usingClause <><br> :quals<br> {OPEXPR<br> :opno 98<br> :opfuncid 67<br> :opresulttype 16<br> :opretset false<br> :opcollid 0<br> :inputcollid 100<br> :args (<br> {VAR<br> :varno 1<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 1<br> :location 36<br> }<br> {VAR<br> :varno 2<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 1<br> :location 48<br> }<br>)<br> :location 47<br> }<br> :alias <><br> :rtindex 3<br> }<br>)<br> :quals <><br> }<br> :targetList (<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 3<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 3<br> :varoattno 1<br> :location 7<br> }<br> :resno 1<br> :resname empname<br> :ressortgroupref 0<br> :resorigtbl 124170<br> :resorigcol 1<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 3<br> :varattno 2<br> :vartype 23<br> :vartypmod -1<br> :varcollid 0<br> :varlevelsup 0<br> :varnoold 3<br> :varoattno 2<br> :location 7<br> }<br> :resno 2<br> :resname empid<br> :ressortgroupref 0<br> :resorigtbl 124170<br> :resorigcol 2<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 3<br> :varattno 3<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 3<br> :varoattno 3<br> :location 7<br> }<br> :resno 3<br> :resname empname<br> :ressortgroupref 0<br> :resorigtbl 124176<br> :resorigcol 1<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 3<br> :varattno 4<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 3<br> :varoattno 4<br> :location 7<br> }<br> :resno 4<br> :resname emplocation<br> :ressortgroupref 0<br> :resorigtbl 124176<br> :resorigcol 2<br> :resjunk false<br> }<br>)<br> :withCheckOptions <><br> :returningList <><br> :groupClause <><br> :havingQual <><br> :windowClause <><br> :distinctClause <><br> :sortClause <><br> :scatterClause <><br> :isTableValueSelect false<br> :limitOffset <><br> :limitCount <><br> :rowMarks <><br> :setOperations <><br> :constraintDeps <><br> :parentStmtType false<br> }</pre><br>|<pre>rewritten parse tree:<br> DETAIL:  (<br> {QUERY<br> :commandType 1<br> :querySource 0<br> :canSetTag true<br> :utilityStmt <><br> :resultRelation 0<br> :hasAggs false<br> :hasWindowFuncs false<br> :hasSubLinks false<br> :hasDynamicFunctions false<br> :hasFuncsWithExecRestrictions false<br> :hasDistinctOn false<br> :hasRecursive false<br> :hasModifyingCTE false<br> :hasForUpdate false<br> :cteList <><br> :rtable (<br> {RTE<br> :alias <><br> :eref<br> {ALIAS<br> :aliasname foo<br> :colnames ("empname" "empid")<br> }<br> :rtekind 0<br> :relid 124170<br> :relkind r<br> :lateral false<br> :inh true<br> :inFromCl true<br> :requiredPerms 2<br> :checkAsUser 0<br> :selectedCols (b 10 11)<br> :modifiedCols (b)<br> :forceDistRandom false<br> :securityQuals <><br> }<br> {RTE<br> :alias <><br> :eref<br> {ALIAS<br> :aliasname bar<br> :colnames ("empname" "emplocation")<br> }<br> :rtekind 0<br> :relid 124176<br> :relkind r<br> :lateral false<br> :inh true<br> :inFromCl true<br> :requiredPerms 2<br> :checkAsUser 0<br> :selectedCols (b 10 11)<br> :modifiedCols (b)<br> :forceDistRandom false<br> :securityQuals <><br> }<br> {RTE<br> :alias <><br> :eref<br> {ALIAS<br> :aliasname unnamed_join<br> :colnames ("empname" "empid" "empname" "emplocation")<br> }<br> :rtekind 2<br> :jointype 0<br> :joinaliasvars (<br> {VAR<br> :varno 1<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 1<br> :location -1<br> }<br> {VAR<br> :varno 1<br> :varattno 2<br> :vartype 23<br> :vartypmod -1<br> :varcollid 0<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 2<br> :location -1<br> }<br> {VAR<br> :varno 2<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 1<br> :location -1<br> }<br> {VAR<br> :varno 2<br> :varattno 2<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 2<br> :location -1<br> }<br>)<br> :lateral false<br> :inh false<br> :inFromCl true<br> :requiredPerms 2<br> :checkAsUser 0<br> :selectedCols (b)<br> :modifiedCols (b)<br> :forceDistRandom false<br> :securityQuals <><br> }<br>)<br> :jointree<br> {FROMEXPR<br> :fromlist (<br> {JOINEXPR<br> :jointype 0<br> :isNatural false<br> :larg<br> {RANGETBLREF<br> :rtindex 1<br> }<br> :rarg<br> {RANGETBLREF<br> :rtindex 2<br> }<br> :usingClause <><br> :quals<br> {OPEXPR<br> :opno 98<br> :opfuncid 67<br> :opresulttype 16<br> :opretset false<br> :opcollid 0<br> :inputcollid 100<br> :args (<br> {VAR<br> :varno 1<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 1<br> :location 36<br> }<br> {VAR<br> :varno 2<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 1<br> :location 48<br> }<br>)<br> :location 47<br> }<br> :alias <><br> :rtindex 3<br> }<br>)<br> :quals <><br> }<br> :targetList (<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 3<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 3<br> :varoattno 1<br> :location 7<br> }<br> :resno 1<br> :resname empname<br> :ressortgroupref 0<br> :resorigtbl 124170<br> :resorigcol 1<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 3<br> :varattno 2<br> :vartype 23<br> :vartypmod -1<br> :varcollid 0<br> :varlevelsup 0<br> :varnoold 3<br> :varoattno 2<br> :location 7<br> }<br> :resno 2<br> :resname empid<br> :ressortgroupref 0<br> :resorigtbl 124170<br> :resorigcol 2<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 3<br> :varattno 3<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 3<br> :varoattno 3<br> :location 7<br> }<br> :resno 3<br> :resname empname<br> :ressortgroupref 0<br> :resorigtbl 124176<br> :resorigcol 1<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 3<br> :varattno 4<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 3<br> :varoattno 4<br> :location 7<br> }<br> :resno 4<br> :resname emplocation<br> :ressortgroupref 0<br> :resorigtbl 124176<br> :resorigcol 2<br> :resjunk false<br> }<br>)<br> :withCheckOptions <><br> :returningList <><br> :groupClause <><br> :havingQual <><br> :windowClause <><br> :distinctClause <><br> :sortClause <><br> :scatterClause <><br> :isTableValueSelect false<br> :limitOffset <><br> :limitCount <><br> :rowMarks <><br> :setOperations <><br> :constraintDeps <><br> :parentStmtType false<br> }<br>)<br> </pre><br>


|XML Representation | 
| :----------- |
|<pre><br> &lt;dxl:Query><br>  &lt;dxl:OutputColumns><br>    <dxl:Ident ColId="1" ColName="empname" TypeMdid="0.25.1.0"/><br>    <dxl:Ident ColId="2" ColName="empid" TypeMdid="0.23.1.0"/><br>    <dxl:Ident ColId="10" ColName="empname" TypeMdid="0.25.1.0"/><br>    <dxl:Ident ColId="11" ColName="emplocation" TypeMdid="0.25.1.0"/><br>  </dxl:OutputColumns><br>  &lt;dxl:CTEList/><br>  <dxl:LogicalJoin JoinType="Inner"><br>    &lt;dxl:LogicalGet><br>      <dxl:TableDescriptor Mdid="0.124170.1.0" TableName="foo"><br>        &lt;dxl:Columns><br>          <dxl:Column ColId="1" Attno="1" ColName="empname" TypeMdid="0.25.1.0" ColWidth="8"/><br>          <dxl:Column ColId="2" Attno="2" ColName="empid" TypeMdid="0.23.1.0" ColWidth="4"/><br>          <dxl:Column ColId="3" Attno="-1" ColName="ctid" TypeMdid="0.27.1.0" ColWidth="6"/><br>          <dxl:Column ColId="4" Attno="-3" ColName="xmin" TypeMdid="0.28.1.0" ColWidth="4"/><br>          <dxl:Column ColId="5" Attno="-4" ColName="cmin" TypeMdid="0.29.1.0" ColWidth="4"/><br>          <dxl:Column ColId="6" Attno="-5" ColName="xmax" TypeMdid="0.28.1.0" ColWidth="4"/><br>          <dxl:Column ColId="7" Attno="-6" ColName="cmax" TypeMdid="0.29.1.0" ColWidth="4"/><br>          <dxl:Column ColId="8" Attno="-7" ColName="tableoid" TypeMdid="0.26.1.0" ColWidth="4"/><br>          <dxl:Column ColId="9" Attno="-8" ColName="gp_segment_id" TypeMdid="0.23.1.0" ColWidth="4"/><br>        </dxl:Columns><br>      </dxl:TableDescriptor><br>    </dxl:LogicalGet><br>    &lt;dxl:LogicalGet><br>      <dxl:TableDescriptor Mdid="0.124176.1.0" TableName="bar"><br>        &lt;dxl:Columns><br>          <dxl:Column ColId="10" Attno="1" ColName="empname" TypeMdid="0.25.1.0" ColWidth="8"/><br>          <dxl:Column ColId="11" Attno="2" ColName="emplocation" TypeMdid="0.25.1.0" ColWidth="8"/><br>          <dxl:Column ColId="12" Attno="-1" ColName="ctid" TypeMdid="0.27.1.0" ColWidth="6"/><br>          <dxl:Column ColId="13" Attno="-3" ColName="xmin" TypeMdid="0.28.1.0" ColWidth="4"/><br>          <dxl:Column ColId="14" Attno="-4" ColName="cmin" TypeMdid="0.29.1.0" ColWidth="4"/><br>          <dxl:Column ColId="15" Attno="-5" ColName="xmax" TypeMdid="0.28.1.0" ColWidth="4"/><br>          <dxl:Column ColId="16" Attno="-6" ColName="cmax" TypeMdid="0.29.1.0" ColWidth="4"/><br>          <dxl:Column ColId="17" Attno="-7" ColName="tableoid" TypeMdid="0.26.1.0" ColWidth="4"/><br>          <dxl:Column ColId="18" Attno="-8" ColName="gp_segment_id" TypeMdid="0.23.1.0" ColWidth="4"/><br>        </dxl:Columns><br>      </dxl:TableDescriptor><br>    </dxl:LogicalGet><br>    <dxl:Comparison ComparisonOperator="=" OperatorMdid="0.98.1.0"><br>      <dxl:Ident ColId="1" ColName="empname" TypeMdid="0.25.1.0"/><br>      <dxl:Ident ColId="10" ColName="empname" TypeMdid="0.25.1.0"/><br>    </dxl:Comparison><br>  </dxl:LogicalJoin><br> </dxl:Query><br> </pre><br>

|Logical Query Expression Tree|
| :----------- |
|<pre><br> Algebrized query:<br> +--CLogicalNAryJoin<br> \|--CLogicalGet "foo" ("foo"), Columns: ["empname" (0), "empid" (1), "ctid" (2), "xmin" (3), "cmin" (4), "xmax" (5), "cmax" (6), "tableoid" (7), "gp_segment_id" (8)] Key sets: {[2,8]}<br> \|--CLogicalGet "bar" ("bar"), Columns: ["empname" (9), "emplocation" (10), "ctid" (11), "xmin" (12), "cmin" (13), "xmax" (14), "cmax" (15), "tableoid" (16), "gp_segment_id" (17)] Key sets: {[2,8]}<br> +--CScalarCmp (=)<br> \|--CScalarIdent "empname" (0)<br> +--CScalarIdent "empname" (9)<br> </pre>|

|Preprocessed Logical Query Expression Tree|
| :----------- |
|<pre><br> Algebrized query:<br> +--CLogicalNAryJoin<br> \|--CLogicalGet "foo" ("foo"), Columns: ["empname" (0), "empid" (1), "ctid" (2), "xmin" (3), "cmin" (4), "xmax" (5), "cmax" (6), "tableoid" (7), "gp_segment_id" (8)] Key sets: {[2,8]}<br> \|--CLogicalGet "bar" ("bar"), Columns: ["empname" (9), "emplocation" (10), "ctid" (11), "xmin" (12), "cmin" (13), "xmax" (14), "cmax" (15), "tableoid" (16), "gp_segment_id" (17)] Key sets: {[2,8]}<br> +--CScalarCmp (=)<br> \|--CScalarIdent "empname" (0)<br> +--CScalarIdent "empname" (9)<br> </pre>|

|Physical Plan|
| :----------- |
|<pre><br> Physical plan:<br> +--CPhysicalMotionGather(master)   rows:1   width:88  rebinds:1   cost:862.000835   origin: [Grp:5, GrpExpr:5]<br> +--CPhysicalInnerHashJoin   rows:1   width:88  rebinds:1   cost:862.000709   origin: [Grp:5, GrpExpr:3]<br> \|--CPhysicalMotionHashDistribute HASHED: [ CScalarIdent "empname" (9), nulls colocated ], opfamilies: (1995,1.0),   rows:1   width:46  rebinds:1   cost:431.000059   origin: [Grp:1, GrpExpr:4]<br> \|  +--CPhysicalTableScan "bar" ("bar")   rows:1   width:46  rebinds:1   cost:431.000013   origin: [Grp:1, GrpExpr:1]<br> \|--CPhysicalTableScan "foo" ("foo")   rows:1   width:42  rebinds:1   cost:431.000023   origin: [Grp:0, GrpExpr:1]<br> +--CScalarCmp (=)   origin: [Grp:4, GrpExpr:0]<br> \|--CScalarIdent "empname" (0)   origin: [Grp:2, GrpExpr:0]<br> +--CScalarIdent "empname" (9)   origin: [Grp:3, GrpExpr:0]<br> </pre><br>|

|DXL Representation | 
| :----------- |
|<pre><br> <dxl:Plan Id="0" SpaceSize="0"><br>   <dxl:GatherMotion InputSegments="0,1" OutputSegments="-1"><br>      &lt;dxl:Properties><br>         <dxl:Cost StartupCost="0" TotalCost="862.000835" Rows="1.000000" Width="28"/><br>      </dxl:Properties><br>      &lt;dxl:ProjList><br>         <dxl:ProjElem ColId="0" Alias="empname"><br>            <dxl:Ident ColId="0" ColName="empname" TypeMdid="0.25.1.0"/><br>         </dxl:ProjElem><br>         <dxl:ProjElem ColId="1" Alias="empid"><br>            <dxl:Ident ColId="1" ColName="empid" TypeMdid="0.23.1.0"/><br>         </dxl:ProjElem><br>         <dxl:ProjElem ColId="9" Alias="empname"><br>            <dxl:Ident ColId="9" ColName="empname" TypeMdid="0.25.1.0"/><br>         </dxl:ProjElem><br>         <dxl:ProjElem ColId="10" Alias="emplocation"><br>            <dxl:Ident ColId="10" ColName="emplocation" TypeMdid="0.25.1.0"/><br>         </dxl:ProjElem><br>      </dxl:ProjList><br>      &lt;dxl:Filter/><br>      &lt;dxl:SortingColumnList/><br>      <dxl:HashJoin JoinType="Inner"><br>         &lt;dxl:Properties><br>            <dxl:Cost StartupCost="0" TotalCost="862.000709" Rows="1.000000" Width="28"/><br>         </dxl:Properties><br>         &lt;dxl:ProjList><br>            <dxl:ProjElem ColId="0" Alias="empname"><br>               <dxl:Ident ColId="0" ColName="empname" TypeMdid="0.25.1.0"/><br>            </dxl:ProjElem><br>            <dxl:ProjElem ColId="1" Alias="empid"><br>               <dxl:Ident ColId="1" ColName="empid" TypeMdid="0.23.1.0"/><br>            </dxl:ProjElem><br>            <dxl:ProjElem ColId="9" Alias="empname"><br>               <dxl:Ident ColId="9" ColName="empname" TypeMdid="0.25.1.0"/><br>            </dxl:ProjElem><br>            <dxl:ProjElem ColId="10" Alias="emplocation"><br>               <dxl:Ident ColId="10" ColName="emplocation" TypeMdid="0.25.1.0"/><br>            </dxl:ProjElem><br>         </dxl:ProjList><br>         &lt;dxl:Filter/><br>         &lt;dxl:JoinFilter/><br>         &lt;dxl:HashCondList><br>            <dxl:Comparison ComparisonOperator="=" OperatorMdid="0.98.1.0"><br>               <dxl:Ident ColId="9" ColName="empname" TypeMdid="0.25.1.0"/><br>               <dxl:Ident ColId="0" ColName="empname" TypeMdid="0.25.1.0"/><br>            </dxl:Comparison><br>         </dxl:HashCondList><br>         <dxl:RedistributeMotion InputSegments="0,1" OutputSegments="0,1"><br>            &lt;dxl:Properties><br>               <dxl:Cost StartupCost="0" TotalCost="431.000059" Rows="1.000000" Width="16"/><br>            </dxl:Properties><br>            &lt;dxl:ProjList><br>               <dxl:ProjElem ColId="9" Alias="empname"><br>                  <dxl:Ident ColId="9" ColName="empname" TypeMdid="0.25.1.0"/><br>               </dxl:ProjElem><br>               <dxl:ProjElem ColId="10" Alias="emplocation"><br>                  <dxl:Ident ColId="10" ColName="emplocation" TypeMdid="0.25.1.0"/><br>               </dxl:ProjElem><br>            </dxl:ProjList><br>            &lt;dxl:Filter/><br>            &lt;dxl:SortingColumnList/><br>            &lt;dxl:HashExprList><br>            <dxl:HashExpr Opfamily="0.1995.1.0"><br>               <dxl:Ident ColId="9" ColName="empname" TypeMdid="0.25.1.0"/><br>            </dxl:HashExpr><br>            </dxl:HashExprList><br>            &lt;dxl:TableScan><br>               &lt;dxl:Properties><br>                  <dxl:Cost StartupCost="0" TotalCost="431.000013" Rows="1.000000" Width="16"/><br>               </dxl:Properties><br>               &lt;dxl:ProjList><br>                  <dxl:ProjElem ColId="9" Alias="empname"><br>                     <dxl:Ident ColId="9" ColName="empname" TypeMdid="0.25.1.0"/><br>                  </dxl:ProjElem><br>                  <dxl:ProjElem ColId="10" Alias="emplocation"><br>                     <dxl:Ident ColId="10" ColName="emplocation" TypeMdid="0.25.1.0"/><br>                  </dxl:ProjElem><br>               </dxl:ProjList><br>               &lt;dxl:Filter/><br>               <dxl:TableDescriptor Mdid="0.124176.1.0" TableName="bar"><br>                  &lt;dxl:Columns><br>                     <dxl:Column ColId="9" Attno="1" ColName="empname" TypeMdid="0.25.1.0" ColWidth="8"/><br>                     <dxl:Column ColId="10" Attno="2" ColName="emplocation" TypeMdid="0.25.1.0" ColWidth="8"/><br>                     <dxl:Column ColId="11" Attno="-1" ColName="ctid" TypeMdid="0.27.1.0" ColWidth="6"/><br>                     <dxl:Column ColId="12" Attno="-3" ColName="xmin" TypeMdid="0.28.1.0" ColWidth="4"/><br>                     <dxl:Column ColId="13" Attno="-4" ColName="cmin" TypeMdid="0.29.1.0" ColWidth="4"/><br>                     <dxl:Column ColId="14" Attno="-5" ColName="xmax" TypeMdid="0.28.1.0" ColWidth="4"/><br>                     <dxl:Column ColId="15" Attno="-6" ColName="cmax" TypeMdid="0.29.1.0" ColWidth="4"/><br>                     <dxl:Column ColId="16" Attno="-7" ColName="tableoid" TypeMdid="0.26.1.0" ColWidth="4"/><br>                     <dxl:Column ColId="17" Attno="-8" ColName="gp_segment_id" TypeMdid="0.23.1.0" ColWidth="4"/><br>                  </dxl:Columns><br>               </dxl:TableDescriptor><br>            </dxl:TableScan><br>         </dxl:RedistributeMotion><br>         &lt;dxl:TableScan><br>            &lt;dxl:Properties><br>               <dxl:Cost StartupCost="0" TotalCost="431.000023" Rows="1.000000" Width="12"/><br>            </dxl:Properties><br>            &lt;dxl:ProjList><br>               <dxl:ProjElem ColId="0" Alias="empname"><br>                  <dxl:Ident ColId="0" ColName="empname" TypeMdid="0.25.1.0"/><br>               </dxl:ProjElem><br>               <dxl:ProjElem ColId="1" Alias="empid"><br>                  <dxl:Ident ColId="1" ColName="empid" TypeMdid="0.23.1.0"/><br>               </dxl:ProjElem><br>            </dxl:ProjList><br>            &lt;dxl:Filter/><br>            <dxl:TableDescriptor Mdid="0.124170.1.0" TableName="foo"><br>               &lt;dxl:Columns><br>                  <dxl:Column ColId="0" Attno="1" ColName="empname" TypeMdid="0.25.1.0" ColWidth="8"/><br>                  <dxl:Column ColId="1" Attno="2" ColName="empid" TypeMdid="0.23.1.0" ColWidth="4"/><br>                  <dxl:Column ColId="2" Attno="-1" ColName="ctid" TypeMdid="0.27.1.0" ColWidth="6"/><br>                  <dxl:Column ColId="3" Attno="-3" ColName="xmin" TypeMdid="0.28.1.0" ColWidth="4"/><br>                  <dxl:Column ColId="4" Attno="-4" ColName="cmin" TypeMdid="0.29.1.0" ColWidth="4"/><br>                  <dxl:Column ColId="5" Attno="-5" ColName="xmax" TypeMdid="0.28.1.0" ColWidth="4"/><br>                  <dxl:Column ColId="6" Attno="-6" ColName="cmax" TypeMdid="0.29.1.0" ColWidth="4"/><br>                  <dxl:Column ColId="7" Attno="-7" ColName="tableoid" TypeMdid="0.26.1.0" ColWidth="4"/><br>                  <dxl:Column ColId="8" Attno="-8" ColName="gp_segment_id" TypeMdid="0.23.1.0" ColWidth="4"/><br>               </dxl:Columns><br>            </dxl:TableDescriptor><br>         </dxl:TableScan><br>       </dxl:HashJoin><br>    </dxl:GatherMotion><br> </dxl:Plan><br> </pre><br>|

| Planned Statement |
| :----------- |
|<pre><br> {PLANNEDSTMT<br> :commandType 1<br> :planGen 1<br> :queryId 0<br> :hasReturning false<br> :hasModifyingCTE false<br> :canSetTag true<br> :transientPlan false<br> :oneoffPlan false<br> :simplyUpdatable false<br> :planTree<br> {MOTION<br> :motionID 2<br> :motionType 1<br> :sendSorted false<br> :hashExprs <><br> :hashFuncs<br> :isBroadcast 0<br> :numSortCols 0<br> :sortColIdx<br> :sortOperators<br> :collations<br> :segidColIdx 0<br> :plan_node_id 1<br> :startup_cost 0.00<br> :total_cost 862.00<br> :plan_rows 1<br> :plan_width 28<br> :targetlist (<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 65001<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 1<br> :location -1<br> }<br> :resno 1<br> :resname empname<br> :ressortgroupref 0<br> :resorigtbl 0<br> :resorigcol 0<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 65001<br> :varattno 2<br> :vartype 23<br> :vartypmod -1<br> :varcollid 0<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 2<br> :location -1<br> }<br> :resno 2<br> :resname empid<br> :ressortgroupref 0<br> :resorigtbl 0<br> :resorigcol 0<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 65001<br> :varattno 3<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 1<br> :location -1<br> }<br> :resno 3<br> :resname empname<br> :ressortgroupref 0<br> :resorigtbl 124176<br> :resorigcol 1<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 65001<br> :varattno 4<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 2<br> :location -1<br> }<br> :resno 4<br> :resname emplocation<br> :ressortgroupref 0<br> :resorigtbl 124176<br> :resorigcol 2<br> :resjunk false<br> }<br>)<br> :qual <><br> :extParam (b)<br> :allParam (b)<br> :flow <><br> :dispatch 2<br> :nMotionNodes 2<br> :nInitPlans 0<br> :sliceTable <><br> :lefttree<br> {HASHJOIN<br> :plan_node_id 2<br> :startup_cost 0.00<br> :total_cost 862.00<br> :plan_rows 1<br> :plan_width 28<br> :targetlist (<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 65000<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 1<br> :location -1<br> }<br> :resno 1<br> :resname empname<br> :ressortgroupref 0<br> :resorigtbl 0<br> :resorigcol 0<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 65000<br> :varattno 2<br> :vartype 23<br> :vartypmod -1<br> :varcollid 0<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 2<br> :location -1<br> }<br> :resno 2<br> :resname empid<br> :ressortgroupref 0<br> :resorigtbl 0<br> :resorigcol 0<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 65001<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 1<br> :location -1<br> }<br> :resno 3<br> :resname empname<br> :ressortgroupref 0<br> :resorigtbl 124176<br> :resorigcol 1<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 65001<br> :varattno 2<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 2<br> :location -1<br> }<br> :resno 4<br> :resname emplocation<br> :ressortgroupref 0<br> :resorigtbl 124176<br> :resorigcol 2<br> :resjunk false<br> }<br>)<br> :qual <><br> :extParam (b)<br> :allParam (b)<br> :flow<br> {FLOW<br> :flotype 0<br> :req_move 0<br> :locustype 0<br> :segindex 0<br> :numsegments 1<br> :hashExprs <><br> :hashOpfamilies <><br> :flow_before_req_move <><br> }<br> :dispatch 0<br> :nMotionNodes 1<br> :nInitPlans 0<br> :sliceTable <><br> :lefttree<br> {MOTION<br> :motionID 1<br> :motionType 0<br> :sendSorted false<br> :hashExprs (<br> {VAR<br> :varno 65001<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 1<br> :location -1<br> }<br>)<br> :hashFuncs 400<br> :isBroadcast 0<br> :numSortCols 0<br> :sortColIdx<br> :sortOperators<br> :collations<br> :segidColIdx 0<br> :plan_node_id 3<br> :startup_cost 0.00<br> :total_cost 431.00<br> :plan_rows 1<br> :plan_width 16<br> :targetlist (<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 65001<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 1<br> :location -1<br> }<br> :resno 1<br> :resname empname<br> :ressortgroupref 0<br> :resorigtbl 124176<br> :resorigcol 1<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 65001<br> :varattno 2<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 2<br> :location -1<br> }<br> :resno 2<br> :resname emplocation<br> :ressortgroupref 0<br> :resorigtbl 124176<br> :resorigcol 2<br> :resjunk false<br> }<br>)<br> :qual <><br> :extParam (b)<br> :allParam (b)<br> :flow <><br> :dispatch 0<br> :nMotionNodes 1<br> :nInitPlans 0<br> :sliceTable <><br> :lefttree<br> {SEQSCAN<br> :plan_node_id 4<br> :startup_cost 0.00<br> :total_cost 431.00<br> :plan_rows 1<br> :plan_width 16<br> :targetlist (<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 1<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 1<br> :location -1<br> }<br> :resno 1<br> :resname empname<br> :ressortgroupref 0<br> :resorigtbl 124176<br> :resorigcol 1<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 1<br> :varattno 2<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 2<br> :location -1<br> }<br> :resno 2<br> :resname emplocation<br> :ressortgroupref 0<br> :resorigtbl 124176<br> :resorigcol 2<br> :resjunk false<br> }<br>)<br> :qual <><br> :extParam (b)<br> :allParam (b)<br> :flow<br> {FLOW<br> :flotype 0<br> :req_move 0<br> :locustype 0<br> :segindex 0<br> :numsegments 0<br> :hashExprs <><br> :hashOpfamilies <><br> :flow_before_req_move <><br> }<br> :dispatch 0<br> :nMotionNodes 0<br> :nInitPlans 0<br> :sliceTable <><br> :lefttree <><br> :righttree <><br> :initPlan <><br> :operatorMemKB 0<br> :scanrelid 1<br> }<br> :righttree <><br> :initPlan <><br> :operatorMemKB 0<br> }<br> :righttree<br> {HASH<br> :plan_node_id 5<br> :startup_cost 431.00<br> :total_cost 431.00<br> :plan_rows 1<br> :plan_width 12<br> :targetlist (<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 65001<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 1<br> :location -1<br> }<br> :resno 1<br> :resname empname<br> :ressortgroupref 0<br> :resorigtbl 0<br> :resorigcol 0<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 65001<br> :varattno 2<br> :vartype 23<br> :vartypmod -1<br> :varcollid 0<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 2<br> :location -1<br> }<br> :resno 2<br> :resname empid<br> :ressortgroupref 0<br> :resorigtbl 0<br> :resorigcol 0<br> :resjunk false<br> }<br>)<br> :qual <><br> :extParam (b)<br> :allParam (b)<br> :flow <><br> :dispatch 0<br> :nMotionNodes 0<br> :nInitPlans 0<br> :sliceTable <><br> :lefttree<br> {SEQSCAN<br> :plan_node_id 6<br> :startup_cost 0.00<br> :total_cost 431.00<br> :plan_rows 1<br> :plan_width 12<br> :targetlist (<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 2<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 1<br> :location -1<br> }<br> :resno 1<br> :resname empname<br> :ressortgroupref 0<br> :resorigtbl 124170<br> :resorigcol 1<br> :resjunk false<br> }<br> {TARGETENTRY<br> :expr<br> {VAR<br> :varno 2<br> :varattno 2<br> :vartype 23<br> :vartypmod -1<br> :varcollid 0<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 2<br> :location -1<br> }<br> :resno 2<br> :resname empid<br> :ressortgroupref 0<br> :resorigtbl 124170<br> :resorigcol 2<br> :resjunk false<br> }<br>)<br> :qual <><br> :extParam (b)<br> :allParam (b)<br> :flow <><br> :dispatch 0<br> :nMotionNodes 0<br> :nInitPlans 0<br> :sliceTable <><br> :lefttree <><br> :righttree <><br> :initPlan <><br> :operatorMemKB 0<br> :scanrelid 2<br> }<br> :righttree <><br> :initPlan <><br> :operatorMemKB 0<br> :skewTable 0<br> :skewColumn 0<br> :skewInherit false<br> :skewColType 0<br> :skewColTypmod 0<br> :rescannable false<br> }<br> :initPlan <><br> :operatorMemKB 0<br> :prefetch_inner true<br> :prefetch_joinqual false<br> :prefetch_qual false<br> :jointype 0<br> :joinqual <><br> :hashclauses (<br> {OPEXPR<br> :opno 98<br> :opfuncid 67<br> :opresulttype 16<br> :opretset false<br> :opcollid 0<br> :inputcollid 100<br> :args (<br> {VAR<br> :varno 65001<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 1<br> :varoattno 1<br> :location -1<br> }<br> {VAR<br> :varno 65000<br> :varattno 1<br> :vartype 25<br> :vartypmod -1<br> :varcollid 100<br> :varlevelsup 0<br> :varnoold 2<br> :varoattno 1<br> :location -1<br> }<br>)<br> :location 0<br> }<br>)<br> :hashqualclauses <><br> }<br> :righttree <><br> :initPlan <><br> :operatorMemKB 0<br> }<br> :rtable (<br> {RTE<br> :alias <><br> :eref<br> {ALIAS<br> :aliasname bar<br> :colnames ("empname" "emplocation")<br> }<br> :rtekind 0<br> :relid 124176<br> :relkind 000<br> :lateral false<br> :inh false<br> :inFromCl true<br> :requiredPerms 2<br> :checkAsUser 0<br> :selectedCols (b)<br> :modifiedCols (b)<br> :forceDistRandom false<br> :securityQuals <><br> }<br> {RTE<br> :alias <><br> :eref<br> {ALIAS<br> :aliasname foo<br> :colnames ("empname" "empid")<br> }<br> :rtekind 0<br> :relid 124170<br> :relkind 000<br> :lateral false<br> :inh false<br> :inFromCl true<br> :requiredPerms 2<br> :checkAsUser 0<br> :selectedCols (b)<br> :modifiedCols (b)<br> :forceDistRandom false<br> :securityQuals <><br> }<br>)<br> :resultRelations <><br> :utilityStmt <><br> :subplans <><br> :rewindPlanIDs (b)<br> :result_partitions <><br> :result_aosegnos <><br> :queryPartOids <><br> :queryPartsMetadata <><br> :numSelectorsPerScanId <><br> :rowMarks <><br> :relationOids (o 124176 124170 124170 124176)<br> :invalItems <><br> :nParamExec 0<br> :nMotionNodes 2<br> :nInitPlans 0<br> :intoPolicy <><br> :query_mem 0<br> :intoClause <><br> :copyIntoClause <><br> :refreshClause <><br> :metricsQueryType 0<br> }<br> </pre><br>|