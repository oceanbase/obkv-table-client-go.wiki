# obkv-table-client-go 接口说明与使用
## 创建客户端实例
``` go
func NewClient(
	configUrl string,
	fullUserName string,
	passWord string,
	sysUserName string,
	sysPassWord string,
	cliConfig *config.ClientConfig) (Client, error)
```
**param**
- configUrl: 从obconfig server获取RSlist的url
- fullUserName: 格式为userName@tenantName#clusterName
- passWord: fullUserName中userName访问OceanBase的密码
- sysUserName: 系统租户下的用户名，只有系统租户下的用户才有权限访问路由表
- sysPassWord: 系统租户下的用户密码
- cliConfig: 客户端配置，具体见config.ClientConfig

**return**
- Client: 客户端接口，接口包含insert、get、update等方法
- error: 错误信息

### ClientConfig
``` go
type ClientConfig struct {
	ConnPoolMaxConnSize int
	ConnConnectTimeOut  time.Duration
	ConnLoginTimeout    time.Duration
	OperationTimeOut    time.Duration
	LogLevel            uint16

	TableEntryRefreshLockTimeout     time.Duration
	TableEntryRefreshTryTimes        int
	TableEntryRefreshIntervalBase    time.Duration
	TableEntryRefreshIntervalCeiling time.Duration

	MetadataRefreshInterval    time.Duration
	MetadataRefreshLockTimeout time.Duration

	RsListLocalFileLocation    string
	RsListHttpGetTimeout       time.Duration
	RsListHttpGetRetryTimes    int
	RsListHttpGetRetryInterval time.Duration
}
```
**以下几个配置项需要关注**
- ConnPoolMaxConnSize: 连接池连接数量，默认值1
- ConnConnectTimeOut: tcp连接连接超时时间，默认1s
- ConnLoginTimeout: 鉴权操作超时时间，默认1s
- OperationTimeOut: 单个请求超时时间，默认10s

### Client
``` go
type Client interface {
	// Insert a record by rowKey.
	Insert(ctx context.Context, tableName string, rowKey []*table.Column, mutateColumns []*table.Column, opts ...ObkvOption) (int64, error)
	// Update a record by rowKey.
	Update(ctx context.Context, tableName string, rowKey []*table.Column, mutateColumns []*table.Column, opts ...ObkvOption) (int64, error)
	// InsertOrUpdate insert or update a record by rowKey.
	// insert if the primary key does not exist, update if it does.
	InsertOrUpdate(ctx context.Context, tableName string, rowKey []*table.Column, mutateColumns []*table.Column, opts ...ObkvOption) (int64, error)
	// Replace a record by rowKey.
	Replace(ctx context.Context, tableName string, rowKey []*table.Column, mutateColumns []*table.Column, opts ...ObkvOption) (int64, error)
	// Increment a record by rowKey.
	Increment(ctx context.Context, tableName string, rowKey []*table.Column, mutateColumns []*table.Column, opts ...ObkvOption) (SingleResult, error)
	// Append a record by rowKey.
	Append(ctx context.Context, tableName string, rowKey []*table.Column, mutateColumns []*table.Column, opts ...ObkvOption) (SingleResult, error)
	// Delete a record by rowKey.
	Delete(ctx context.Context, tableName string, rowKey []*table.Column, opts ...ObkvOption) (int64, error)
	// Get a record by rowKey.
	Get(ctx context.Context, tableName string, rowKey []*table.Column, getColumns []string, opts ...ObkvOption) (SingleResult, error)
	// NewBatchExecutor create a batch executor.
	NewBatchExecutor(tableName string) BatchExecutor
	// Close closes the client.
	// close will disconnect all connections and exit all goroutines.
	Close()
}
```
- Insert: 写入一条记录
- Update: 更新一条记录
- InsertOrUpdate: 写入或更新一条记录（主键不存在时写入，主键存在时更新）
- Replace: 替换一条记录
- Increment: 对记录中的某些整型列进行自增，mutateColumns代表的是增加的delta值，可以使用func WithReturnAffectedEntity(returnAffectedEntity bool) ObkvOption方法返回增加后的值，delta值只支持signed类型
- Append: 对记录中的某些字符串列进行追加，mutateColumns代表的是增加的delta值，可以使用func WithReturnAffectedEntity(returnAffectedEntity bool) ObkvOption方法返回增加后的值
- Delete: 删除一条记录
- Get: 获取一条记录
- NewBatchExecutor: 创建一个批量执行器
- Close: 关闭客户端

## 列
Column代表表中的一列，有列名和列值两个属性。
``` go
type Column struct {
	name  string
	value interface{}
}
```
我们提供了构造列的方法
``` go
func NewColumn(name string, value interface{}) *Column {
	return &Column{name: name, value: value}
}
```
## 单操作
### Insert
``` go
// Insert a record by rowKey.
Insert(ctx context.Context, tableName string, rowKey []*table.Column, mutateColumns []*table.Column, opts ...ObkvOption) (int64, error)
```
**param**
- ctx: 用于控制接口超时
- tableName: 表名
- rowKey: 主键
- mutateColumns: 主键外的其他要写入的列
- opts: 扩展项，不需要填写

**return**
- int64: affected row, 影响的行数
- error: 错误信息，包括错误码和错误message

**demo**
``` go
// CREATE TABLE test(c1 bigint, c2 bigint, PRIMARY KEY(c1)) PARTITION BY hash(c1) partitions 2;
func main() {
	const (
		configUrl    = "xxx"
		fullUserName = "user@tenant#cluster"
		passWord     = ""
		sysUserName  = "sysUser"
		sysPassWord  = ""
		tableName    = "test"
	)

	cfg := config.NewDefaultClientConfig()
	cli, err := client.NewClient(configUrl, fullUserName, passWord, sysUserName, sysPassWord, cfg)
	if err != nil {
		panic(err)
	}

	ctx, _ := context.WithTimeout(context.Background(), time.Duration(1000)*time.Millisecond) // 1000ms
	rowKey := []*table.Column{table.NewColumn("c1", int64(1))}
	mutateColumns := []*table.Column{table.NewColumn("c2", int64(2))}
	affectRows, err := cli.Insert(
		ctx,
		tableName,
		rowKey,
		mutateColumns,
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(affectRows)
}
```
- 在demo中，我们往test表中写入了(1, 2), 其中1为主键c1的值，2为普通列c2的值
- 在demo中，我们通过context控制了Insert接口的执行时间最大为1000ms

### Get
``` go
// Get a record by rowKey.
Get(ctx context.Context, tableName string, rowKey []*table.Column, getColumns []string, opts ...ObkvOption) (SingleResult, error)
```
**param**
- ctx: 用于控制接口超时
- tableName: 表名
- rowKey: 主键
- getColumns: 需要获取的列的列名，填nil返回所有列
- opts: 扩展项，不需要填写

**return**
- SingleResult: 获取的结果, 可以通过Value(columnName string) interface{}方法获取对应的列值结果
- error: 错误信息，包括错误码和错误message
``` go
type SingleResult interface {
	AffectedRows() int64
	Value(columnName string) interface{}
	RowKey() []interface{}
}
```
- Value方法中的columnName大小写不敏感

**demo**
``` go
// CREATE TABLE test(c1 bigint, c2 varchar(20), PRIMARY KEY(c1)) PARTITION BY hash(c1) partitions 2;
func main() {
	const (
		configUrl    = "xxx"
		fullUserName = "user@tenant#cluster"
		passWord     = ""
		sysUserName  = "sysUser"
		sysPassWord  = ""
		tableName    = "test"
	)

	cfg := config.NewDefaultClientConfig()
	cli, err := client.NewClient(configUrl, fullUserName, passWord, sysUserName, sysPassWord, cfg)
	if err != nil {
		panic(err)
	}

	// insert
	ctx, _ := context.WithTimeout(context.Background(), time.Duration(1000)*time.Millisecond) // 1000ms
	rowKey := []*table.Column{table.NewColumn("c1", int64(1))}
	insertColumns := []*table.Column{table.NewColumn("c2", int64(2))}
	affectRows, err := cli.Insert(
		ctx,
		tableName,
		rowKey,
		insertColumns,
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(affectRows)

	// get
	selectColumns := []string{"c1", "c2"}
	result, err := cli.Get(
		ctx,
		tableName,
		rowKey,
		selectColumns,
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(result.Value("c1"))
	fmt.Println(result.Value("c2"))
}
```
- 在demo中，我们往test表中写入了(1, 2), 其中1为主键c1的值，2为普通列c2的值
- 在demo中，我们通过rowkey(c1=1)获取了记录，通过Value获取到'c1'和'c2'的值

### Delete
``` go
// Delete a record by rowKey.
Delete(ctx context.Context, tableName string, rowKey []*table.Column, opts ...ObkvOption) (int64, error)
```
**param**
- ctx: 用于控制接口超时
- tableName: 表名
- rowKey: 主键
- opts: 扩展项，不需要填写

**return**
- int64: affected row, 影响的列数
- error: 错误信息，包括错误码和错误message

**demo**
``` go
// CREATE TABLE test(c1 bigint, c2 varchar(20), PRIMARY KEY(c1)) PARTITION BY hash(c1) partitions 2;
func main() {
	const (
		configUrl    = "xxx"
		fullUserName = "user@tenant#cluster"
		passWord     = ""
		sysUserName  = "sysUser"
		sysPassWord  = ""
		tableName    = "test"
	)

	cfg := config.NewDefaultClientConfig()
	cli, err := client.NewClient(configUrl, fullUserName, passWord, sysUserName, sysPassWord, cfg)
	if err != nil {
		panic(err)
	}

	// insert
	ctx, _ := context.WithTimeout(context.Background(), time.Duration(1000)*time.Millisecond) // 1000ms
	rowKey := []*table.Column{table.NewColumn("c1", int64(1))}
	insertColumns := []*table.Column{table.NewColumn("c2", int64(2))}
	affectRows, err := cli.Insert(
		ctx,
		tableName,
		rowKey,
		insertColumns,
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(affectRows)

	// delete
	affectRows, err = cli.Delete(
		ctx,
		tableName,
		rowKey,
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(affectRows)
}
```
- 在demo中，我们往test表中写入了(1, 2), 其中1为主键c1的值，2为普通列c2的值
- 在demo中，我们通过rowkey(c1=1)删除了记录

### Update
``` go
// Update a record by rowKey.
Update(ctx context.Context, tableName string, rowKey []*table.Column, mutateColumns []*table.Column, opts ...ObkvOption) (int64, error)
```
**param**
- ctx: 用于控制接口超时
- tableName: 表名
- rowKey: 主键
- mutateColumns: 主键外的其他要更新的列
- opts: 扩展项，不需要填写

**return**
- int64: affected row, 影响的行数
- error: 错误信息，包括错误码和错误message

**demo**
``` go
// CREATE TABLE test(c1 bigint, c2 bigint, PRIMARY KEY(c1)) PARTITION BY hash(c1) partitions 2;
func main() {
	const (
		configUrl    = "xxx"
		fullUserName = "user@tenant#cluster"
		passWord     = ""
		sysUserName  = "sysUser"
		sysPassWord  = ""
		tableName    = "test"
	)

	cfg := config.NewDefaultClientConfig()
	cli, err := client.NewClient(configUrl, fullUserName, passWord, sysUserName, sysPassWord, cfg)
	if err != nil {
		panic(err)
	}

	// insert
	ctx, _ := context.WithTimeout(context.Background(), time.Duration(1000)*time.Millisecond) // 1000ms
	rowKey := []*table.Column{table.NewColumn("c1", int64(1))}
	insertColumns := []*table.Column{table.NewColumn("c2", int64(2))}
	affectRows, err := cli.Insert(
		ctx,
		tableName,
		rowKey,
		insertColumns,
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(affectRows)

	// update c2(2) -> c2(3)
	updateColumns := []*table.Column{table.NewColumn("c2", int64(3))}
	affectRows, err = cli.Update(
		ctx,
		tableName,
		rowKey,
		updateColumns,
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(affectRows)
}
```
- 在demo中，我们往test表中写入了(1, 2), 其中1为主键c1的值，2为普通列c2的值
- 在demo中，我们更新了test表中rowkey(c1)为1的的记录，将c2从2更新为3

### InsertOrUpdate
``` go
// InsertOrUpdate insert or update a record by rowKey.
// insert if the primary key does not exist, update if it does.
InsertOrUpdate(ctx context.Context, tableName string, rowKey []*table.Column, mutateColumns []*table.Column, opts ...ObkvOption) (int64, error)
```
**param**
- ctx: 用于控制接口超时
- tableName: 表名
- rowKey: 主键
- mutateColumns: 主键外的其他要写入或更新的列
- opts: 扩展项，不需要填写

**return**
- int64: affected row, 影响的行数
- error: 错误信息，包括错误码和错误message

**demo**
``` go
// CREATE TABLE test(c1 bigint, c2 bigint, PRIMARY KEY(c1)) PARTITION BY hash(c1) partitions 2;
func main() {
	const (
		configUrl    = "xxx"
		fullUserName = "user@tenant#cluster"
		passWord     = ""
		sysUserName  = "sysUser"
		sysPassWord  = ""
		tableName    = "test"
	)

	cfg := config.NewDefaultClientConfig()
	cli, err := client.NewClient(configUrl, fullUserName, passWord, sysUserName, sysPassWord, cfg)
	if err != nil {
		panic(err)
	}

	// insert
	ctx, _ := context.WithTimeout(context.Background(), time.Duration(1000)*time.Millisecond) // 1000ms
	rowKey := []*table.Column{table.NewColumn("c1", int64(1))}
	mutateColumns := []*table.Column{table.NewColumn("c2", int64(2))}
	affectRows, err := cli.InsertOrUpdate(
		ctx,
		tableName,
		rowKey,
		mutateColumns,
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(affectRows)

	// update
	mutateColumns = []*table.Column{table.NewColumn("c2", int64(3))}
	affectRows, err = cli.InsertOrUpdate(
		ctx,
		tableName,
		rowKey,
		mutateColumns,
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(affectRows)
}
```
- 在demo中，我们调用InsertOrUpdate接口往test表中写入了(1, 2), 其中1为主键c1的值，2为普通列c2的值
- 在demo中，我们调用InsertOrUpdate接口更新了test表中rowkey(c1)为1的的记录，将c2从2更新为3

### Replace
``` go
// Replace a record by rowKey.
Replace(ctx context.Context, tableName string, rowKey []*table.Column, mutateColumns []*table.Column, opts ...ObkvOption) (int64, error)
```
**param**
- ctx: 用于控制接口超时
- tableName: 表名
- rowKey: 主键
- mutateColumns: 主键外的其他要替换的列
- opts: 扩展项，不需要填写

**return**
- int64: affected row, 影响的行数
- error: 错误信息，包括错误码和错误message

**demo**
``` go
// CREATE TABLE test(c1 bigint, c2 bigint, PRIMARY KEY(c1)) PARTITION BY hash(c1) partitions 2;
func main() {
	const (
		configUrl    = "xxx"
		fullUserName = "user@tenant#cluster"
		passWord     = ""
		sysUserName  = "sysUser"
		sysPassWord  = ""
		tableName    = "test"
	)

	cfg := config.NewDefaultClientConfig()
	cli, err := client.NewClient(configUrl, fullUserName, passWord, sysUserName, sysPassWord, cfg)
	if err != nil {
		panic(err)
	}

	// insert
	ctx, _ := context.WithTimeout(context.Background(), time.Duration(1000)*time.Millisecond) // 1000ms
	rowKey := []*table.Column{table.NewColumn("c1", int64(1))}
	insertColumns := []*table.Column{table.NewColumn("c2", int64(2))}
	affectRows, err := cli.Insert(
		ctx,
		tableName,
		rowKey,
		insertColumns,
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(affectRows)

	// replace c2(2) -> c2(3)
	replaceColumns := []*table.Column{table.NewColumn("c2", int64(3))}
	affectRows, err = cli.Replace(
		ctx,
		tableName,
		rowKey,
		replaceColumns,
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(affectRows)
}
```
- 在demo中，我们往test表中写入了(1, 2), 其中1为主键c1的值，2为普通列c2的值
- 在demo中，我们替换了test表中rowkey(c1)为1的的记录，将c2从2替换为3

### Increment
``` go
// Increment a record by rowKey.
Increment(ctx context.Context, tableName string, rowKey []*table.Column, mutateColumns []*table.Column, opts ...ObkvOption) (SingleResult, error)
```
**param**
- ctx: 用于控制接口超时
- tableName: 表名
- rowKey: 主键
- mutateColumns: 主键外的其他要increment的列
- opts: 扩展项，不需要填写

**return**
- int64: affected row, 影响的行数
- error: 错误信息，包括错误码和错误message

**constraint**
- 只支持在signed列上进行increment

**demo**
``` go
// CREATE TABLE test(c1 bigint, c2 bigint, PRIMARY KEY(c1)) PARTITION BY hash(c1) partitions 2;
func main() {
	const (
		configUrl    = "xxx"
		fullUserName = "user@tenant#cluster"
		passWord     = ""
		sysUserName  = "sysUser"
		sysPassWord  = ""
		tableName    = "test"
	)

	cfg := config.NewDefaultClientConfig()
	cli, err := client.NewClient(configUrl, fullUserName, passWord, sysUserName, sysPassWord, cfg)
	if err != nil {
		panic(err)
	}

	// insert
	ctx, _ := context.WithTimeout(context.Background(), time.Duration(1000)*time.Millisecond) // 1000ms
	rowKey := []*table.Column{table.NewColumn("c1", int64(1))}
	insertColumns := []*table.Column{table.NewColumn("c2", int64(2))}
	affectRows, err := cli.Insert(
		ctx,
		tableName,
		rowKey,
		insertColumns,
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(affectRows)

	// increment c2(2) -> c2(2) + (3) = c2(5)
	incrementColumns := []*table.Column{table.NewColumn("c2", int64(3))}
	res, err := cli.Increment(
		ctx,
		tableName,
		rowKey,
		incrementColumns,
		client.WithReturnRowKey(true),         // return rowKey if you need
		client.WithReturnAffectedEntity(true), // return result entity if you need
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(res.AffectedRows())
	fmt.Println(res.RowKey())
	fmt.Println(res.Value("c2"))
}
```
- 在demo中，我们往test表中写入了(1, 2), 其中1为主键c1的值，2为普通列c2的值
- 在demo中，我们通过主键c1=1, 将c2的值增加3
- 在demo中，我们通过WithReturnRowKey(true)返回了主键
- 在demo中，我们通过WithReturnAffectedEntity(true)返回了修改后的列，知道c2被修改成了5

### Append
``` go
// Append a record by rowKey.
Append(ctx context.Context, tableName string, rowKey []*table.Column, mutateColumns []*table.Column, opts ...ObkvOption) (SingleResult, error)
```
**param**
- ctx: 用于控制接口超时
- tableName: 表名
- rowKey: 主键
- mutateColumns: 主键外的其他的append的列
- opts: 扩展项，不需要填写

**return**
- int64: affected row, 影响的行数
- error: 错误信息，包括错误码和错误message

**constraint**
- observer 3.x只支持在varchar列上进行append
- observer 4.x版本支持在char、varchar列上进行append，append后列长度不允许超过1M

**demo**
``` go
// CREATE TABLE test(c1 bigint, c2 varchar(20), PRIMARY KEY(c1)) PARTITION BY hash(c1) partitions 2;
func main() {
	const (
		configUrl    = "xxx"
		fullUserName = "user@tenant#cluster"
		passWord     = ""
		sysUserName  = "sysUser"
		sysPassWord  = ""
		tableName    = "test"
	)

	cfg := config.NewDefaultClientConfig()
	cli, err := client.NewClient(configUrl, fullUserName, passWord, sysUserName, sysPassWord, cfg)
	if err != nil {
		panic(err)
	}

	// insert
	ctx, _ := context.WithTimeout(context.Background(), time.Duration(1000)*time.Millisecond) // 1000ms
	rowKey := []*table.Column{table.NewColumn("c1", int64(1))}
	insertColumns := []*table.Column{table.NewColumn("c2", "hello")}
	affectRows, err := cli.Insert(
		ctx,
		tableName,
		rowKey,
		insertColumns,
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(affectRows)

	// append c2(2) -> c2("hello") + (" oceanbase") = c2("hello oceanbase")
	appendColumns := []*table.Column{table.NewColumn("c2", " oceanbase")}
	res, err := cli.Append(
		ctx,
		tableName,
		rowKey,
		appendColumns,
		client.WithReturnRowKey(true),         // return rowKey if you need
		client.WithReturnAffectedEntity(true), // return result entity if you need
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(res.AffectedRows())
	fmt.Println(res.RowKey())
	fmt.Println(res.Value("c2"))
}
```
- 在demo中，我们往test表中写入了(1, 'hello'), 其中1为主键c1的值，'hello'为普通列c2的值
- 在demo中，我们通过主键c1=1, 将c2的值追加' oceanbase'
- 在demo中，我们通过WithReturnRowKey(true)返回了主键
- 在demo中，我们通过WithReturnAffectedEntity(true)返回了修改后的列，知道c2被修改成了'hello oceanbase'

## 批量操作
### 创建批量执行器
``` go
// NewBatchExecutor create a batch executor.
NewBatchExecutor(tableName string) BatchExecutor
```
**param**
- tableName: 表名

**return**
- BatchExecutor: 批量执行器
``` go
type BatchExecutor interface {
	// AddInsertOp add an insert operation to the batch executor.
	AddInsertOp(rowKey []*table.Column, mutateValues []*table.Column, opts ...ObkvOption) error
	// AddUpdateOp add an update operation to the batch executor.
	AddUpdateOp(rowKey []*table.Column, mutateValues []*table.Column, opts ...ObkvOption) error
	// AddInsertOrUpdateOp add an insertOrUpdate operation to the batch executor
	AddInsertOrUpdateOp(rowKey []*table.Column, mutateValues []*table.Column, opts ...ObkvOption) error
	// AddReplaceOp add a replace operation to the batch executor
	AddReplaceOp(rowKey []*table.Column, mutateValues []*table.Column, opts ...ObkvOption) error
	// AddIncrementOp add an increment operation to the batch executor
	AddIncrementOp(rowKey []*table.Column, mutateValues []*table.Column, opts ...ObkvOption) error
	// AddAppendOp add an append operation to the batch executor
	AddAppendOp(rowKey []*table.Column, mutateValues []*table.Column, opts ...ObkvOption) error
	// AddDeleteOp add a delete operation to the batch executor
	AddDeleteOp(rowKey []*table.Column, opts ...ObkvOption) error
	// AddGetOp add a get operation to the batch executor.
	AddGetOp(rowKey []*table.Column, getColumns []string, opts ...ObkvOption) error
	// Execute a batch operation.
	// batch operation only ensures atomicity of a single partition.
	// BatchOperationResult contains the results of all operations.
	Execute(ctx context.Context) (BatchOperationResult, error)
}
```
- AddInsertOp: 添加insert操作
- AddUpdateOp: 添加update操作
- AddInsertOrUpdateOp: 添加insertOrUpdate操作
- AddReplaceOp: 添加replace操作
- AddIncrementOp: 添加increment操作
- AddAppendOp: 添加append操作
- AddDeleteOp: 添加delete操作
- AddGetOp: 添加get操作
- SetIsAtomic: 设置当前的批量操作是否是原子的，默认为true，代表批量操作里面只有有一个操作失败了就会终止执行，返回错误；当设置为false时，即使出错了也会继续执行后续的操作
- Execute: 执行批量操作，执行的结果为BatchOperationResult
``` go
type BatchOperationResult interface {
	GetResults() []*protocol.ObTableOperationResponse
	Size() int
}
```
- GetResults: 获取结果数组
- Size: 获取结果数量

**demo**
``` go
// CREATE TABLE test(c1 bigint, c2 varchar(20), PRIMARY KEY(c1)) PARTITION BY hash(c1) partitions 2;
func main() {
	const (
		configUrl    = "xxx"
		fullUserName = "user@tenant#cluster"
		passWord     = ""
		sysUserName  = "sysUser"
		sysPassWord  = ""
		tableName    = "test"
	)
	cfg := config.NewDefaultClientConfig()
	cli, err := client.NewClient(configUrl, fullUserName, passWord, sysUserName, sysPassWord, cfg)
	if err != nil {
		panic(err)
	}

	batchExecutor := cli.NewBatchExecutor(tableName)

	rowKey1 := []*table.Column{table.NewColumn("c1", int64(1))}
	rowKey2 := []*table.Column{table.NewColumn("c1", int64(2))}
	selectColumns1 := []string{"c1"}
	selectColumns2 := []string{"c2"}
	err = batchExecutor.AddGetOp(rowKey1, selectColumns1)
	if err != nil {
		panic(err)
	}
	err = batchExecutor.AddGetOp(rowKey2, selectColumns2)
	if err != nil {
		panic(err)
	}

	ctx, _ := context.WithTimeout(context.Background(), time.Duration(1000)*time.Millisecond) // 1000ms
	res, err := batchExecutor.Execute(ctx)
	if err != nil {
		panic(err)
	}

  if res.Size() != 2 {
		panic(err)
	}
	println(res.GetResults()[0].Entity().GetProperty("c1"))
	println(res.GetResults()[1].Entity().GetProperty("c2"))
}
```
- 这是一个multi get的demo，一个batch操作中包含了两个get操作
- demo中，返回的结果有两个，我们从结果0中获取c1的值，从结果1中获取c2的值
