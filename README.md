# 接口自动化测试框架（pytest + requests + Allure）

基于 pytest + requests + Allure 的接口自动化测试框架，用例使用 YAML 编写，支持接口依赖、参数提取、多种断言方式、数据库断言、钉钉通知和 Jenkins 持续集成。

## 一、技术栈

| 技术 | 说明 |
| --- | --- |
| Python 3.8+ | 开发语言 |
| pytest | 用例组织、fixture、钩子 |
| requests | 接口请求 |
| PyYAML | 读取 YAML 用例 |
| jsonpath | 响应字段提取 |
| allure-pytest | 测试报告 |
| PyMySQL、redis、pymongo、clickhouse_sqlalchemy | 数据库连接与断言 |
| pandas | Excel、CSV 数据读取 |
| python-jenkins | 查询构建信息 |
| PyQt5 | 用例生成工具 |

## 二、目录结构

```text
api-auto-project/
├── base/                       # 基础封装
│   ├── apiutil.py              # 接口请求基类
│   ├── apiutil_business.py     # 业务场景请求封装
│   ├── generateId.py           # 生成随机 ID
│   ├── new_testcase_tools.py   # 用例生成工具
│   ├── new_tools.ui            # 工具界面文件
│   └── removefile.py           # 清理测试产物
├── common/                     # 公共方法
│   ├── assertions.py           # 断言封装
│   ├── connection.py           # MySQL、Redis、MongoDB、ClickHouse、SSH
│   ├── debugtalk.py            # 动态参数函数
│   ├── dingRobot.py            # 钉钉机器人
│   ├── handleExcel.py          # Excel 读取
│   ├── operationcsv.py         # CSV 操作
│   ├── operxml.py              # XML 操作
│   ├── Pjenkins.py             # Jenkins 构建查询
│   ├── readyaml.py             # YAML 读写
│   ├── recordlog.py            # 日志
│   ├── semail.py               # 邮件发送
│   ├── sendrequest.py          # 请求发送
│   └── two_dimension_data.py   # 表格打印
├── conf/                       # 配置
│   ├── config.ini              # 环境、数据库、邮箱、SSH
│   ├── operationConfig.py      # 读取 ini
│   └── setting.py              # 路径与全局参数
├── data/                       # 测试数据
│   ├── loginName.yaml          # 登录接口用例
│   ├── login_data.csv          # 登录账号数据
│   ├── vehicleNo.csv           # 车牌数据
│   ├── 测试数据.xls
│   └── sql/                    # SQL 断言语句
├── testcase/                   # 测试用例
│   ├── Business interface/     # 业务场景
│   ├── ProductManager/         # 商品、订单
│   └── Single interface/       # 单接口
├── report/                     # 测试报告
├── logs/                       # 日志
├── conftest.py                 # 全局钩子
├── environment.xml             # 报告环境信息
├── extract.yaml                # 接口依赖参数
├── pytest.ini                  # pytest 配置
├── requirements.txt
└── run.py                      # 运行入口
```

## 三、运行机制

### 1. 全局配置

`conf/config.ini` 保存接口地址、数据库、邮箱、SSH 等配置。`conf/setting.py` 保存路径、日志级别、报告类型和钉钉通知开关。

### 2. 全局 fixture

`conftest.py` 中的 `clear_extract` 在会话开始时清空 `extract.yaml` 和 `report/temp`，避免上次执行的参数残留。

`testcase/conftest.py` 中的 `system_login` 在会话开始时读取 `data/loginName.yaml` 执行登录，并将 token 写入 `extract.yaml`，后续用例通过 `${get_extract_data(token)}` 引用。

### 3. 用例执行

用例写在 YAML 文件中，由 `base/apiutil.py` 的 `specification_yaml` 方法解析并执行，包括请求参数替换、请求发送、响应断言和参数提取。

### 4. 参数关联

`extract.yaml` 保存接口依赖参数。提取使用 jsonpath 或正则表达式，引用格式为 `${get_extract_data(key)}`。

## 四、用例写法

```yaml
- baseInfo:
    api_name: 用户登录
    url: /dar/user/login
    method: post
    header:
      Content-Type: application/x-www-form-urlencoded;charset=UTF-8
  testCase:
    - case_name: 用户名和密码正确登录验证
      data:
        user_name: test_user
        passwd: your_password
      validation:
        - contains: { 'error_code': None }
        - eq: { 'msg': '登录成功' }
      extract:
        token: $.token
```

`baseInfo` 描述接口信息，`testCase` 描述用例数据。请求参数类型使用 `params`、`data`、`json` 或 `files`，需要和请求头保持一致。

## 五、断言方式

| 断言 | 写法 | 说明 |
| --- | --- | --- |
| 包含 | `contains: { 'message': 'success' }` | 响应文本包含指定内容 |
| 相等 | `eq: { 'state': '已入网' }` | 字段值等于预期值 |
| 不相等 | `ne: { 'state': '已入网' }` | 字段值不等于预期值 |
| 任意值 | `rv: { 'data': 2 }` | 断言字段存在 |
| 数据库 | `db: select * from sys_user where ...` | 执行 SQL 并断言结果 |

多个断言按顺序执行，`contains` 需要写在 `eq`、`ne` 前面。

## 六、接口 Mock 与测试数据

- `data/` 目录保存 YAML、CSV、Excel 和 SQL 文件。
- `common/debugtalk.py` 提供时间戳、随机车牌、CSV 账号等动态参数函数。
- 用例中的文件上传参数使用 `files` 字段，文件路径相对于项目根目录。

## 七、运行与报告

```bash
# 安装依赖
pip install -r requirements.txt

# 执行全部用例并生成报告
python run.py

# 只执行用例
pytest --alluredir ./report/temp --clean-alluredir

# 查看报告
allure serve ./report/temp
```

`run.py` 支持两种报告：`REPORT_TYPE=allure` 时生成 Allure 报告，`REPORT_TYPE=tm` 时生成 tmreport 报告。

## 八、持续集成与通知

- `common/Pjenkins.py` 通过 python-jenkins 查询构建号、构建状态、控制台日志和测试报告。
- `conftest.py` 的 `pytest_terminal_summary` 汇总用例总数、通过数、失败数、错误数和耗时。
- `conf/setting.py` 中的 `dd_msg` 控制是否推送钉钉消息，`common/dingRobot.py` 负责加签和发送。

## 九、注意事项

1. 运行前先修改 `conf/config.ini` 中的接口地址和数据库配置。
2. 需要安装 Allure 命令行工具，否则 `run.py` 无法打开报告。
3. `extract.yaml` 保存接口依赖参数，每次执行前会清空，不需要手动维护。
4. 登录接口在会话开始时执行一次，登录失败会导致后续用例无法运行。
5. 用例中的请求头、参数类型和实际接口保持一致，否则会出现签名或参数错误。
6. 钉钉机器人的 `access_token` 和 `secret` 需要替换为自己的配置。
