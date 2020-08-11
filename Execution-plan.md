1º Check if tools are running in Benchmark (malware detect and code coverage)

Tests using app pairs from small sample.

1. P2 (org.pyload.android.client) - Can access the storage of mobile devices. Malware difficulty detect.
2. P4 (com.content.ugly.meter) - Can take photos. Malware easy detect.
3. P6 (com.northpark.beautycamera) - Can take photos. Malware difficulty detect.
4. P9 (cz.romario.opensudoku) - Game apps. Malware easy detect.

Run these 4 app pairs for 5 minutes. Each tool individually, just one time.(malware detect)

* python3 main.py -tools monkey -t 300 -r 1
* python3 main.py -tools droidbot -t 300 -r 1
* python3 main.py -tools humanoid -t 300 -r 1  (start the service)
* python3 main.py -tools droidmate -t 300 -r 1
* python3 main.py -tools sapienz -t 300 -r 1
* python3 main.py -tools stoat -t 300 -r 1

Tests using just this app pair from small sample.

1. P9 (cz.romario.opensudoku) - Game apps. Malware easy detect.

Run this app pairs for 5 and 10 minutes. Each tool individually, just one time.(code coverage)

* python3 main.py -tools monkey -t 300 600 -r 1
* python3 main.py -tools droidbot -t 300 600 -r 1
* python3 main.py -tools humanoid -t 300 600 -r 1  (start the service)
* python3 main.py -tools droidmate -t 300 600 -r 1
* python3 main.py -tools sapienz -t 300 600 -r 1
* python3 main.py -tools stoat -t 300 600 -r 1

------------------------------------------------------------------

2º Accuracy tools in detect the malicious apps (from David Lo paper)

Execute Benchmark with 102 pair from the large sample.

Run the 102 pairs but each automated test case generation tool is only allowed to run for one minute, and one time

* python3 main.py -tools monkey droidbot humanoid droidmate sapienz stoat -t 60 -r 1

------------------------------------------------------------------

3º Discovery code coverage

Tests using all app pairs from small sample (10 pairs)

Execute Benchmark in 3 different times: 1, 5 and 10 minutes, each time for 5 times, with all test case generation tool.

* python3 main.py -tools monkey droidbot humanoid droidmate sapienz stoat -t 60 300 600 -r 5