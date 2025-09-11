# Caton Media XStream SDK

The Caton Media XStream SDK provides a seamless and efficient solution for connecting to Caton Media XStream. This empowers developers to effortlessly send and receive real-time streams across multiple endpoints. With the reliability of SLA-guaranteed services offered by Caton Media XStream, application developers can enhance users' Quality of Experience (QoE) significantly.

Moreover, it is versatile, supporting multiple operating systems, including Linux, Windows, Mac, iOS, Android, and more.

<center>
<img src="https://global.caton.cloud/storage/cmxs_imgs/cmxs.png" />
</center>

If you have any questions or need other platform or OS, please contact with us. Our email is github@catontechnology.com .

All released packages have documents and examples showing how to use Caton Media XStream SDK. For more examples please visit <a href="https://github.com/caton-cmxs-examples/caton-cmxs-examples"> Caton CMXS Examples git </a>.


# System Requirment

## Linux

Linux 3.10.0 and later, gcc 4.8.5 and later

## Windows

Windows 10 and later. MSVC 140. The MSVC 140 can be get from https://learn.microsoft.com/en-ca/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2015-2017-2019-and-2022 .

## macOS

macOs 11.0 and later.

## Android

Adnroid NDK r17c and later. The arm64-v8a's libc++_shared.so is required.

## iOS

macOs 11.0 and later. iOS 11.0 and later.

## TVOS

macOs 12.6 and later. TVOS 14.0 and later.

# Usage

The usage is very sample. The docs and examples can be referenced.



# Examples

To run these examples, please visit <a href="https://caton.cloud/console/xstream">Caton Media XStream</a> and get the parameters:

- key
- device id

and the server please use "https://caton.cloud".


## C Interface examples

C Interface examples shows how to use the C interface.

The example_c.c shows the simple usage of C interface.

The example_c_select.c shows how to use selector in receiver.

The example_c_redundancy.c shows how to use redundancy.


### Build the examples

We can use CMakeList.txt to generate a makefile and make it.

#### On linux based OS

you can generate makefile as:

```

cmake -S . -B /path/to/cmake/output \
    [-DEXAMPLE_INC_DIR_CMXS=/path/to/cmxs/include] \
    [-DEXAMPLE_LIB_DIR_CMXS=/path/to/cmxs/lib] \
    [-DEXAMPLE_OUTPUT_DIR=/path/to/output] \
    [cross compile options]
```

then run make to build it.


#### On Windows:


Firstly, establish the environment by run vcvarsall.bat

secondly, you can generate makefile as:

```

cmake -G"NMake Makefiles" -S . -B /path/to/cmake/output \
    [-DEXAMPLE_INC_DIR_CMXS=/path/to/cmxs/include] \
    [-DEXAMPLE_LIB_DIR_CMXS=/path/to/cmxs/lib] \
    [-DEXAMPLE_OUTPUT_DIR=/path/to/output] \
    [cross compile options]

```

then run nmake to build it.

### Run the examples

 * For sending data:

```
   
./cmxs_c_example -s https://hello.caton.cloud -d hello_device -k hello_key -m send
  
```

 * For receiving data:

simple example:

```
./cmxs_c_example -s https://hello.caton.cloud -d hello_device2 -k hello_key2 -m receive
   
```

selector example:

```
./cmxs_c_example_select -s https://hello.caton.cloud -d hello_device2 -k hello_key2

```

  * For redundancy:

1) Send multicast RTP data to port 8888.

2) Send data:

The one use the following params:

```
./cmxs_c_example_redundancy -s https://hello.caton.cloud -d src_dev_1 -k hellow_key -m send --local_ip 127.0.0.1 --peer_ip 127.0.0.1 --local_redundancy_port 5000 --local_timesync_port 5001 --peer_redundancy_port 6000 --peer_timesync_port 6001 --local_data_port 7000 --peer_data_port 8000 --ptp_if_ip 192.168.29.128 --ptp_multicast_ip 224.0.0.88 --ptp_port 8888

```

Another one use the following params:

```
./cmxs_c_example_redundancy -s https://hello.caton.cloud -d src_dev_2 -k hellow_key -m send --local_ip 127.0.0.1 --peer_ip 127.0.0.1 --local_redundancy_port 6000 --local_timesync_port 6001 --peer_redundancy_port 5000 --peer_timesync_port 5001 --local_data_port 8000 --peer_data_port 7000 --ptp_if_ip 192.168.29.128 --ptp_multicast_ip 224.0.0.88 --ptp_port 8888

```

3) Receive data:

The one use the following params:

```
./cmxs_c_example_redundancy -s https://hello.caton.cloud -d out_dev_1 -k hello_key -m receive --local_ip 127.0.0.1 --peer_ip 127.0.0.1 --local_redundancy_port 3000 --local_timesync_port 3001 --peer_redundancy_port 4000 --peer_timesync_port 4001 --local_data_port 9000 --peer_data_port 10000 --ptp_if_ip 192.168.29.128 --ptp_multicast_ip 224.0.0.86 --ptp_port 8886

```

Another one use the following params:

```
./cmxs_c_example_redundancy -s https://hello.caton.cloud -d out_dev_2 -k hello_key -m receive --local_ip 127.0.0.1 --peer_ip 127.0.0.1 --local_redundancy_port 4000 --local_timesync_port 4001 --peer_redundancy_port 3000 --peer_timesync_port 3001 --local_data_port 10000 --peer_data_port 9000 --ptp_if_ip 192.168.29.128 --ptp_multicast_ip 224.0.0.86 --ptp_port 8886
```

4) Receie RTP data from multicast port 8886


## C++ Interface examples

C++ Interface example shows how to use the C++ interface.

The example_cpp.cpp shows the simple usage of C++ interface.

The example_cpp_select.cpp shows how to use selector in receiver.

The example_c_redundancy.cpp shows how to use redundancy.


### Build the examples

We can use CMakeList.txt to generate a makefile and make it.

#### On linux based OS

you can generate makefile as:

```
cmake -S . -B /path/to/cmake/output \
    [-DEXAMPLE_INC_DIR_CMXS=/path/to/cmxs/include] \
    [-DEXAMPLE_LIB_DIR_CMXS=/path/to/cmxs/lib] \
    [-DEXAMPLE_OUTPUT_DIR=/path/to/output] \
    [cross compile options]
```

then run make to build it.

#### On Windows

Firstly, establish the environment by run vcvarsall.bat

secondly, you can generate makefile as:

```
cmake -G"NMake Makefiles" -S . -B /path/to/cmake/output \
    [-DEXAMPLE_INC_DIR_CMXS=/path/to/cmxs/include] \
    [-DEXAMPLE_LIB_DIR_CMXS=/path/to/cmxs/lib] \
    [-DEXAMPLE_OUTPUT_DIR=/path/to/output] \
    [cross compile options]
```

then run nmake to build it.

### Run the examples

 * For sending data:

```
./cmxs_cpp_example -s https://hello.caton.cloud -d hello_device -k hello_key -m send
```

 * For receiving data:

simple example:

```
./cmxs_cpp_example -s https://hello.caton.cloud -d hello_device2 -k hello_key2 -m receive

```

selector example:

```
./cmxs_cpp_example_select -s https://hello.caton.cloud -d hello_device2 -k hello_key2
```

  * For redundancy:

1) Send multicast RTP data to port 8888.

2) Send data:

The one use the following params:

```
./cmxs_cpp_example_redundancy -s https://hello.caton.cloud -d src_dev_1 -k hellow_key -m send --local_ip 127.0.0.1 --peer_ip 127.0.0.1 --local_redundancy_port 5000 --local_timesync_port 5001 --peer_redundancy_port 6000 --peer_timesync_port 6001 --local_data_port 7000 --peer_data_port 8000 --ptp_if_ip 192.168.29.128 --ptp_multicast_ip 224.0.0.88 --ptp_port 8888
```

Another one use the following params:

```
./cmxs_cpp_example_redundancy -s https://hello.caton.cloud -d src_dev_2 -k hellow_key -m send --local_ip 127.0.0.1 --peer_ip 127.0.0.1 --local_redundancy_port 6000 --local_timesync_port 6001 --peer_redundancy_port 5000 --peer_timesync_port 5001 --local_data_port 8000 --peer_data_port 7000 --ptp_if_ip 192.168.29.128 --ptp_multicast_ip 224.0.0.88 --ptp_port 8888
```

3) Receive data:

The one use the following params:

```
./cmxs_cpp_example_redundancy -s https://hello.caton.cloud -d out_dev_1 -k hello_key -m receive --local_ip 127.0.0.1 --peer_ip 127.0.0.1 --local_redundancy_port 3000 --local_timesync_port 3001 --peer_redundancy_port 4000 --peer_timesync_port 4001 --local_data_port 9000 --peer_data_port 10000 --ptp_if_ip 192.168.29.128 --ptp_multicast_ip 224.0.0.86 --ptp_port 8886
```

Another one use the following params:

```
./cmxs_cpp_example_redundancy -s https://hello.caton.cloud -d out_dev_2 -k hello_key -m receive --local_ip 127.0.0.1 --peer_ip 127.0.0.1 --local_redundancy_port 4000 --local_timesync_port 4001 --peer_redundancy_port 3000 --peer_timesync_port 3001 --local_data_port 10000 --peer_data_port 9000 --ptp_if_ip 192.168.29.128 --ptp_multicast_ip 224.0.0.86 --ptp_port 8886
```

4) Receie RTP data from multicast port 8886
