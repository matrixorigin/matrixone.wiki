# Step 1
install graphviz
```
apt-get install graphviz
yum install graphviz
brew install graphviz
Download and install: http://www.graphviz.org/Download_windows.php
```

# Step 2
clone matrixone
```
git clone https://github.com/matrixorigin/matrixone.git
```
turn on push model
```
cd matrixone
vi etc/launch-tae-CN-tae-DN/cn.toml
```
cn.toml/Line43: turn-on-push-model = true

launch matrixone
```
make build
./mo-service -debug-http :9876  -launch ./etc/launch-tae-CN-tae-DN/launch.toml
```
You can use any port you want.

# Step 3
clone mo-load
```
git clone https://github.com/matrixorigin/mo-load.git
```

load data
```
cd mo-load
./start.sh -m SYSBENCH -n 10 -s 100000
```
The last number means the size of tables, you can choose a number in {100,1000,10000,100000,1000000,10000000,100000000}

run test
```
./start.sh -c cases/sysbench/point_select_10_100000_prepare/
```
The last number in front of '_prepare' should be the same as you loaded.

# Step 4
listen when running test
```
mkdir profile_result
cd profile_result
curl http://localhost:9876/debug/pprof/heap > mem
curl http://localhost:9876/debug/pprof/profile > cpu
```

# Step 5
view profile
```
go tool pprof -http=:8000 cpu
go tool pprof -http=:8000 mem
```