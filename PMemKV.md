测试环境 ubuntu20 阿里云持久化内存型实例 

```
apt-get update
apt install cmake

apt-get install ndctl daxctl
ndctl create-namespace -f -e namespace0.0 --mode=devdax

ndctl create-namespace -f -e namespace0.0 --mode=fsdax
mkfs -t ext4 /dev/pmem0
mkdir /mnt/sdb
mount -o dax,noatime /dev/pmem0 /mnt/sdb
df -h

apt-get install libpmem-dev librpmem-dev libpmemblk-dev libpmemlog-dev libpmemobj-dev libpmempool-dev libpmempool-dev -y

git clone https://github.com.cnpmjs.org/pmem/pmemkv.git 

apt install autoconf automake build-essential cmake libdaxctl-dev libndctl-dev libnuma-dev libtbb-dev libtool rapidjson-dev -y

git clone https://github.com.cnpmjs.org/pmem/pmdk.git
cd pmdk
make -j$(nproc)
make
apt install autoconf automake build-essential cmake libdaxctl-dev -y

apt-get install -y pkg-config
apt-get install -y pandoc
make
make install

git clone https://github.com.cnpmjs.org/pmem/libpmemobj-cpp
cd libpmemobj-cpp/
mkdir build
cd build
cmake ..

apt-get install valgrind -y
make -j$(nproc)
su -c 'make install'


git clone https://github.com.cnpmjs.org/memkind/memkind.git
cd memkind
./autogen.sh
./configure
make
su -c 'make install'

cd ~
cd pmemkv/
mkdir ./build
cd ./build
cmake .. -DBUILD_TESTS=ON -DCMAKE_BUILD_TYPE=Debug
make -j$(nproc)

./example-pmemkv_basic_c /mnt/sdb/test_pmemkv

```