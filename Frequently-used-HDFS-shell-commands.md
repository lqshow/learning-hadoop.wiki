### 格式化namenode

```shell
hadoop namenode -format
```
### 查看hadoop版本
```shell
hadoop version
```

### 查看使用情况
```shell
hadoop fs -df hdfs:/
```

### 统计指定点目录，文件和字节数
```sbtshell
hadoop fs -count hdfs:/
hadoop fs -count hdfs:///user/linqiong
```

###  See how much space this directory occupies in HDFS.
```sbtshell
hadoop fs -du -s -h output
```

### 复制文件到本地文件系统

```shell
hadoop fs -get /user/hadoop/file localfile
hadoop fs -get hdfs://host:port/user/hadoop/file localfile
hadoop fs -copyToLocal input/issues.csv ~/Downloads/test.csv
```

### 跨云复制

```shell
hadoop fs -cp /user/hadoop/file1 /user/hadoop/file2

HADOOP_USER_NAME=hadoop hadoop fs -cp /workspace/TASK/a7c6b64e-5f65-43b2-ae45-14ded9ab982d hdfs://host:port/workspace/TASK
```

### 从本地文件系统复制文件到目标文件系统

```shell
hadoop fs -put localfile /user/hadoop/file
hadoop fs -put localfile hdfs://host:port/hadoop/hadoopfile
hadoop fs -copyFromLocal ~/Downloads/issues.csv input
```

### 创建目录

```shell
hadoop fs -mkdir <paths>

hadoop fs -mkdir -p /user/linqiong		# 创建用户目录
hadoop fs -mkdir /user/linqiong/testdir		# 创建目录
```

### 将路径指定文件的内容输出到*stdout*

```shell
hadoop fs -cat hdfs://host1:port1/file1
```

### 统计hdfs文件行数

```Shell
hadoop fs -text /user/targeting/qiong_lin/data/baidu/2015-10-29/4 | wc -l
```

### 查看文件前几行

```shell
hadoop fs -text /user/targeting/qiong_lin/data/baidu/2015-10-29/4 | head -4
```

### 重命名

```shell
hadoop fs -mv /user/qiong.lin/shaded.jar /user/qiong.lin/shaded.jar.bak
```

### 删除目录和文件

```shell
hadoop fs -rm -r input/test
```

### 创建空文件

```shell
hadoop fs -touchz input/new_file
```