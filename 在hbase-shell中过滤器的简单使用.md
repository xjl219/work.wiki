# 在hbase shell中过滤器的简单使用

[原文](https://me.csdn.net/qq_27078095)

在hbase shell中查询数据，可以在hbase shell中直接使用过滤器：

    # hbase shell
    > scan 'testByCrq', FILTER=>"ValueFilter(=,'substring:111')"
    - 1
    - 2
    
    

如上命令所示，查询的是表名为testByCrq，过滤方式是通过value过滤，匹配出value含111的数据。 

因在hbase shell中一些操作比较麻烦（比如删除字符需先按住ctrl在点击退格键），且退出后，查询的历史纪录不可考，故如下方式是比较方便的一种：

    # echo "scan 'testByCrq', FILTER=>\"ValueFilter(=,'substring:111')\"" | hbase shell
    - 1
    
    

如上命令，可在**bash**中直接使用，表名是testByCrq，过滤方式是通过value过滤，匹配出value含111的数据，中间的`"`需要用`\`转义。

**以下介绍在hbase shell中常用的过滤器：**

    > scan 'testByCrq', FILTER=>"RowFilter(=,'substring:111')"
    - 1
    
    

如上命令所示，查询的是表名为testByCrq，过滤方式是通过rowkey过滤，匹配出rowkey含111的数据。

    > scan 'testByCrq', FILTER=>"RowFilter(=,'binary:0111486816556')"
    - 1
    
    

如上命令所示，查询的是表名为testByCrq，过滤方式是通过rowkey过滤，匹配出rowkey等于0111486816556的数据。

    > scan 'testByCrq', FILTER=>"RowFilter(<=,'binary:0111486816556')"
    - 1
    
    

如上命令所示，查询的是表名为testByCrq，过滤方式是通过rowkey过滤，匹配出rowkey小于等于0111486816556的数据。

    > scan 'testByCrq', FILTER=>"ValueFilter(=,'substring:111')"
    - 1
    
    

如上命令所示，查询的是表名为testByCrq，过滤方式是通过value过滤，匹配出value含111的数据。

    > scan 'testByCrq', FILTER=>"FamilyFilter(=,'substring:f')"
    - 1
    
    

如上命令所示，查询的是表名为testByCrq，过滤方式是通过列簇过滤，匹配出列簇含f的数据。 

注：substring不能使用小于等于等符号。

    > scan 'testByCrq', FILTER=>"PrefixFilter('00000')"
    - 1
    
    

如上命令所示，查询的是表名为testByCrq，过滤方式是通过前缀过滤过滤的是行键，匹配出前缀为00000的数据。