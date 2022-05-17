**MDP Test**

_**Planned statement verification**_

MDP test takes a minidump file as input, and outputs a new minidump file. The output minidump file is identical to the input minidump file if no behavioral change in ORCA is expected. This is because the input minidump file has both the query and planned statement information. ORCA consumes the query portion and passes it through, and outputs the new planned statement. The verification process is essentially comparing the new planned statement to the old one.

![image](https://user-images.githubusercontent.com/99771015/168878529-478e56cc-7163-4464-b497-a8ce9cefb578.png)

_**Procedure**_
* cd src/backend/gporca
* cmake -GNinja -H. -Bbuild
* cd build
* ninja
* ctest -j8
* ctest -j8 --rerun-failed --output-on-failure > /tmp/test.out
* python ../scripts/fix_mdps.py --logFile /tmp/test.out 

