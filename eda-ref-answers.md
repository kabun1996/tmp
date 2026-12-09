参考系统基线：77 道题
用法：每道题单独提问（最好每题开一个新对话，避免前面的问答影响后面）。把参考系统的完整回答（包括它给的出处）粘贴到对应题目下面的「回答」处。答不出或报错的，也照实粘贴。


Q001
问题：在 SKILL 中，如何把浮点数 1.2 转换成保留三位小数的字符串 "1.200"，以便与另一个字符串匹配？

回答：
用 `sprintf` 的 `%0.3f` 格式指定保留三位小数：

```skill
let((value text)
  value = 1.2
  text = sprintf(nil "%0.3f" value)
  ; text is "1.200"
)
```

`nil` 表示不把结果赋给变量；`sprintf` 会返回格式化后的字符串。你也可以直接把结果与另一个字符串比较，例如：

```skill
equal(sprintf(nil "%0.3f" 1.2) "1.200")
```

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language User Guide › Formatted Output
- [2] Cadence SKILL Language User Guide › Displaying SKILL Data › The printf Function
- [3] Cadence SKILL Language Reference › sprintf
- [4] Cadence SKILL Language User Guide › Formatted Output › Writing Formatted Output to a String Variable (sprintf)
- [5] Cadence SKILL Language User Guide › Mixed-Mode Arithmetic › Type Conversion Functions (fix and float)
- [6] 团队 SKILL 脚本 › lrhMaskGeoUniqueRuleFilePath
- [7] 团队 SKILL 脚本 › lrhMaskGeoCompileOneRule
- [8] Cadence SKILL Development Reference › where › Examples

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
1160ms
[sprintf, SKILL, float formatting] → 8 段 · hybrid
```


Q002
问题：In SKILL, how can the maximum and minimum values in a list of numbers be obtained?

回答：
SKILL 的 `max` 和 `min` 接收的是**多个数值参数**，不是一个列表。对列表用 `apply` 将元素作为参数传入：

```skill
let((nums)
  nums = list(4 2 9 -1)
  list(apply('max nums) apply('min nums))
)
; => (9 -1)
```

空列表不能这样求最大值或最小值；请先检查列表是否为空。

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language User Guide › SKILL Lists
- [2] Cadence SKILL Language User Guide › Searching Lists
- [3] Virtuoso Technology Data SKILL Reference › techCreateWireProfile › Arguments
- [4] Cadence SKILL Language User Guide › List Accessing
- [5] Cadence User Interface SKILL Reference › List Box Functions
- [6] Cadence User Interface SKILL Reference › View Display List Functions
- [7] Cadence User Interface SKILL Reference › hiCreateFloatSpinBox › Arguments
- [8] Cadence SKILL Language Reference › max
- [9] Calibre SVRF Manual v2022.2 › max
- [10] Calibre SVRF Manual v2022.2 › MAX
- [11] Cadence SKILL Language Reference › min
- [12] Calibre SVRF Manual v2022.2 › min

Agent 轨迹：
```
AGENT TOOL TRACE · 3 STEPS
#1 search_kb
1253ms
[SKILL max min list, max min] → 8 段 · hybrid
#2 lookup_api
18ms
max → 4 段 (official)
#3 lookup_api
15ms
min → 4 段 (official)
```


Q003
问题：在 SKILL 中，用什么函数判断一个数据是不是字符串？

回答：
用 `stringp(data)` 判断。若 `data` 是字符串，返回 `t`；否则返回 `nil`。

```skill
stringp("hello") ; => t
stringp(123)     ; => nil
```

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language Reference › stringp
- [2] 团队 SKILL 脚本 › CreatePinsValidStructuredMappingsP
- [3] 团队 SKILL 脚本 › UpdateInstParam
- [4] 团队 SKILL 脚本 › lrhMaskGeoLotaIsDigitChar / lrhMaskGeoLotaIsIdentStart / lrhMaskGeoLotaIsIdentChar / lrhMaskGeoLotaTokenize

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 lookup_api
5ms
stringp → 4 段 (official)
```


Q004
问题：Is there a SKILL function that converts a string to a floating-point number?

回答：
`atof`。用法：`atof("123.456")` 返回 123.456，非数字串返回 nil；加第二参数 `t` 时串里混有非数字字符也返回 nil，如 `atof("123abc" t)`。

**参考手册出处：**
- [1] Cadence SKILL Language Reference › atof
- [2] 团队 SKILL 脚本 › alignBuslineMain
- [3] OCEAN Reference › temp
- [4] 团队 SKILL 脚本 › lrhMaskGeoSelfCheck

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 lookup_api
3ms
atof → 4 段 (official)
```


Q005
问题：在 SKILL 中，如何将字符串 "abcdf" 里的字符 f 替换为 e？

回答：
pcreReplace(pcreCompile("f") "abcdf" "e" 0) ; => "abcde"

**参考手册出处：**
- [1] Cadence SKILL Language Reference › buildString
- [2] OCEAN Reference › Concatenating a List of Strings with Separation Characters (buildString)
- [3] Cadence SKILL Language User Guide › Concatenating Strings › Concatenating a List of Strings with Separation Characters (buildString)
- [4] 团队 SKILL 脚本 › HLINStrReplace
- [5] Cadence SKILL Language Reference › sprintf
- [6] Cadence SKILL Language User Guide › Formatted Output › Writing Formatted Output to a String Variable (sprintf)
- [7] Virtuoso Parameterized Cell Reference › Using Parameterized Properties › Using sprintf to Assign a Parameterized Property
- [8] 团队 SKILL 脚本 › lrhMaskGeoUniqueRuleFilePath
- [9] Cadence SKILL Language Reference › pcreReplace
- [10] Cadence SKILL Language Reference › pcreReplace › Arguments
- [11] Cadence SKILL Language Reference › pcreReplace › Examples
- [12] Virtuoso Layout Suite SKILL Reference › dbRegVPLGenCreateCellName › Example

Agent 轨迹：
```
AGENT TOOL TRACE · 4 STEPS
#1 lookup_api
8ms
buildString → 4 段 (official)
#2 lookup_api
5ms
sprintf → 4 段 (official)
#3 lookup_api
3ms
pcreReplace → 4 段 (official)
#4 lookup_api
8ms
pcreCompile → 4 段 (official)
```


Q006
问题：在 SKILL 中能否创建文件夹（目录），可以使用哪些函数？

回答：
可以。Virtuoso SKILL 有两个原生函数，按是否需要补建父目录来选：

- **`createDir("./results")`**：只创建最后一级目录。父目录必须已存在，否则会报错。
- **`createDirHier("./runs/corner1/results")`**：逐级创建路径中缺少的目录，适合父目录可能不存在的情况。

两者在新建成功时返回 `t`，目标目录已存在时返回 `nil`。如果关心的是“目录现在是否存在”，而不是“本次是否新建”，用 `isDir("./runs/corner1/results")` 检查。

**参考手册出处：**
- [1] Cadence SKILL Language Reference › createDir
- [2] Cadence SKILL Language User Guide › Working with Directories › Creating a Directory (createDir)
- [3] Cadence SKILL Language Reference › changeWorkingDir › Examples
- [4] Cadence SKILL Language Reference › system
- [5] Plotter Configuration User Guide › Configuring Spooling Systems
- [6] Plotter Configuration User Guide › AIX Spooling System
- [7] Calibre SVRF Manual v2022.2 › Layout System
- [8] Cadence SKILL Language Reference › isDir
- [9] Cadence SKILL Language User Guide › Checking File Status › Checking if a Path Exists and if it is the Name of a Directory (isDir)
- [10] Calibre Interactive User's Manual › Examples
- [11] Calibre Interactive (Classic GUI) User's Manual › Examples
- [12] Cadence SKILL Language Reference › createDirHier

Agent 轨迹：
```
AGENT TOOL TRACE · 5 STEPS
#1 lookup_api
166ms
createDirHierarchy → 0 段 (missing)
#2 lookup_api
4ms
createDir → 4 段 (official)
#3 lookup_api
64ms
system → 4 段 (official)
#4 lookup_api
5ms
isDir → 4 段 (official)
#5 lookup_api
2ms
createDirHier → 3 段 (official)
```


Q007
问题：Is there a SKILL function that removes the first few elements of a list, for example the first two elements?

回答：
Use `nthcdr(n myList)` to skip the first `n` elements. It returns the remaining tail without modifying the original list.

```skill
nthcdr(2 '(a b c d))  ; => (c d)
```

For exactly two elements, `cddr(myList)` is shorthand for `nthcdr(2 myList)`.

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language Reference › caar, caaar, caadr, cadr, caddr, cdar, cddr, ... › Value Returned
- [2] Cadence SKILL Language Reference › caar, caaar, caadr, cadr, caddr, cdar, cddr, ...
- [3] Virtuoso ADE SKILL Reference › ansCdlGetSegmentConnections › Examples
- [4] Cadence SKILL Language Reference › setf Helper Functions
- [5] Cadence SKILL Language Reference › nthcdr
- [6] Cadence SKILL Language User Guide › Applying cdr to a List a Given Number of Times (nthcdr)
- [7] Cadence SKILL Language User Guide › Overuse of the Functions Combining car and cdr

Agent 轨迹：
```
AGENT TOOL TRACE · 2 STEPS
#1 lookup_api
2ms
cddr → 4 段 (mention)
#2 lookup_api
3ms
nthcdr → 4 段 (official)
```


Q008
问题：SKILL 中有没有函数可以把字符串按空格分开并转成 list？

回答：
用 `parseString`，第二个参数写 `" "` 就只按空格拆分，返回字符串列表：

```skill
parseString("M1  M2 M3" " ")
; => ("M1" "M2" "M3")
```

连续空格默认不会产生空字符串。若省略第二个参数，制表符、换行符等空白字符也会作为分隔符。

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language Reference › parseString
- [2] Cadence SKILL Language Reference › parseString › Description
- [3] Cadence SKILL Language Reference › parseString › Examples
- [4] Virtuoso Layout Suite XL: Basic Editing User Guide › Object Creation FAQs › How do I create pins by reading data from a text file?

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 lookup_api
11ms
parseString → 4 段 (official)
```


Q009
问题：Is there a SKILL function to get the version of the Cadence software currently in use?

回答：
Yes. Enter `getVersion()` in the Virtuoso Command Interpreter Window (CIW) to get the full version string of the running session, including the hotfix version. Use `getVersion(t)` if you want only the subversion string.

**参考手册出处：**
- [1] Cadence SKILL Language Reference › getVersion
- [2] Cadence SKILL Language Reference › getVersion › Value Returned
- [3] Cadence SKILL Language User Guide › System Environment › Getting the Current Version Number of Cadence Software (getVersion)

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 lookup_api
3ms
getVersion → 3 段 (official)
```


Q010
问题：在 Virtuoso SKILL 中，dbCompressPointArray 能否用来找出 path 点列中的拐点？

回答：
可以。对开放的 path，用 `dbCompressPointArray(path~>points nil)`。第二个参数 `nil` 表示点列不闭合。函数会去掉直线段上多余的共线中间点，保留首尾端点，**所以返回点列中除首尾以外的点就是拐点**。

例如，`(0,0) → (1,0) → (2,0) → (2,3)` 压缩后是 `(0,0) → (2,0) → (2,3)`，唯一的拐点是 `(2,0)`。函数返回新的点列，不会修改原 path。

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › dbCompressPointArray
- [2] Virtuoso Studio Design Environment SKILL Reference › Shape Conversion Functions

Agent 轨迹：
```
AGENT TOOL TRACE · 2 STEPS
#1 lookup_api
2ms
dbCompressPointArray → 2 段 (official)
#2 check_skill
157ms
run → PASS
```


Q011
问题：如何把已经画好的版图 cellview 导出（dump）成 SKILL 代码？

回答：
let((cv dumpFile targetRelease includeRefs)
  dumpFile = "/tmp/layout_dump.il" ; Existing file will be overwritten.
  targetRelease = "6.1"            ; Target reader release.
  includeRefs = nil                ; Set to t to also dump referenced cellviews.

  cv = geGetEditCellView()
  unless(cv && cv~>cellViewType == "maskLayout"
    error("Activate the layout window to export, then run again.\n")
  )
  unless(dbWriteSkill(cv dumpFile "w" targetRelease nil includeRefs t)
    error("Could not write %s\n" dumpFile)
  )
  printf("Exported %s/%s/%s to %s\n"
    cv~>libName cv~>cellName cv~>viewName dumpFile)
)

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › dbWriteSkill
- [2] Virtuoso Studio Design Environment SKILL Reference › dbWriteSkill › Description
- [3] Virtuoso Studio Design Environment SKILL Reference › dbWriteSkill › Arguments
- [4] Virtuoso Studio Design Environment SKILL Reference › dbWriteSkillWithLib › Related Topics
- [5] Virtuoso Studio Design Environment SKILL Reference › dbWriteSkillWithLib › Arguments
- [6] Calibre Interactive User's Manual › Layout Export in Cadence Virtuoso
- [7] Calibre Interactive (Classic GUI) User's Manual › Layout Export in Cadence Virtuoso
- [8] Virtuoso ADE SKILL Reference › maeExportCornersToCSV
- [9] Virtuoso ADE SKILL Reference › maeExportCornersToSDB
- [10] Virtuoso Layout Suite SKILL Reference › iccIsConnected
- [11] Virtuoso Studio Design Environment SKILL Reference › dbWriteSkill › Examples
- [12] Virtuoso Studio Design Environment SKILL Reference › geGetEditCellView

Agent 轨迹：
```
AGENT TOOL TRACE · 5 STEPS
#1 lookup_api
223ms
leHiDumpSkill → 0 段 (missing)
#2 lookup_api
4ms
dbWriteSkill → 4 段 (official)
#3 search_kb
1165ms
[layout, SKILL, Dump, cellview] → 8 段 · hybrid
#4 lookup_api
12ms
geGetEditCellView → 4 段 (official)
#5 search_kb
959ms
[dbWriteSkill, 6.1, cvId, Examples] → 8 段 · hybrid
```


Q012
问题：How can the path of the library containing an opened cellView be obtained?

回答：
If `cv` is the open cellView ID, `ddGetObj(cv~>libName)~>readPath` returns the library’s directory, not the cell or view subdirectory.

For the cellView currently being edited, run this in the CIW:

```skill
ddGetObj(geGetEditCellView()~>libName)~>readPath
```

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › geGetEditCellView
- [2] Virtuoso MultiTech Framework User Guide › Example
- [3] Virtuoso Layout Suite SKILL Reference › mptSetLayerColoringMethod › Examples
- [4] Virtuoso Studio Design Environment SKILL Reference › dbGetInstTransform › Examples
- [5] Virtuoso Studio Design Environment SKILL Reference › ddGetObj
- [6] Virtuoso Studio Design Environment SKILL Reference › ddGetObj › Description
- [7] Cadence Integrators Toolkit Database Reference › ddGetObj
- [8] Virtuoso Studio Design Environment SKILL Reference › ddGetObj › Arguments
- [9] Cadence Integrators Toolkit Database Reference › ddGetObj › Arguments
- [10] Cadence Integrators Toolkit Database Reference › ddGetObj › Description
- [11] 团队 SKILL 脚本 › lrhMaskBooleanRegressionSmoke
- [12] 团队 SKILL 脚本 › lrhMaskGeoGetTechFile

Agent 轨迹：
```
AGENT TOOL TRACE · 3 STEPS
#1 lookup_api
17ms
geGetEditCellView → 4 段 (official)
#2 lookup_api
12ms
ddGetObj → 4 段 (official)
#3 search_kb
923ms
[ddGetObj, readPath, libName] → 7 段 · hybrid
```


Q013
问题：在 SKILL 中，如何生成一个随机的、可用于赋值的符号名？

回答：
用 `gensym("tmp")` 生成一个不与已有符号重名的新符号，再用 `set` 给它赋值。`gensym` 返回的是**符号**而不是字符串；名称由前缀和数字组成，保证唯一，但不保证随机。

```skill
let((sym)
  sym = gensym("tmp")
  set(sym 42)
  eval(sym)  ; => 42
)
```

关键区别：`set(sym 42)` 给 `sym` **指向的符号**赋值；`sym = 42` 则会覆盖局部变量 `sym` 本身。

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language Reference › gensym
- [2] 团队 SKILL 脚本 › CreatePinsLabelRangeBuildMenu
- [3] Cadence SKILL Language User Guide › Excessive Use of gensym and concat
- [4] Cadence SKILL Language Reference › eval
- [5] Cadence SKILL Language Reference › eval › Arguments
- [6] Cadence SKILL Language User Guide › Evaluating an Expression in an Environment (eval)
- [7] Cadence SKILL Language User Guide › Evaluating an Expression (eval)
- [8] Cadence SKILL Language Reference › set

Agent 轨迹：
```
AGENT TOOL TRACE · 3 STEPS
#1 lookup_api
5ms
gensym → 4 段 (official)
#2 lookup_api
8ms
eval → 4 段 (official)
#3 lookup_api
313ms
set → 1 段 (official)
```


Q014
问题：Virtuoso SKILL 中有没有能返回两个层的图形交叠区域坐标的函数？

回答：
有。如果输入是**两个版图层名**，可以用 `abeLayerAnd` 求交集，再用 `abeIslandIterator` 直接读出交叠区域的多边形顶点，不需要在版图上创建临时图形。

下面这段可直接在 CIW 运行，求当前编辑 cellview **顶层** `M1/drawing` 和 `M2/drawing` 的交集：

```skill
let((layer1 layer2 purpose a b overlap iter pts result)
  layer1 = "M1"
  layer2 = "M2"
  purpose = "drawing"

  unless(abeInit(geGetEditCellView() ?depth 0)
    error("Cannot initialize ABE.\n")
  )
  unwindProtect(
    progn(
      a = abeLayerFromCellView(layer1 ?purpose purpose)
      b = abeLayerFromCellView(layer2 ?purpose purpose)
      overlap = abeNewLayer()
      unless(abeLayerAnd(a b overlap)
        error("Layer intersection failed.\n")
      )
      iter = abeIslandIterator(overlap)
      while(pts = iter->next
        result = cons(pts result)
      )
    )
    abeDone()
  )
  reverse(result)
)
```

返回值是**多边形列表**，每个子列表是一块交叠区域的边界顶点，不是外接框。没有面积交叠时返回 `nil`；只碰边或碰点不算。若要把子实例中的图形也算进去，去掉 `?depth 0`。

如果手头**已经有两组多边形顶点**，则更简单：直接调用 `dbPointArrayAnd(cv pointLists1 pointLists2)` 即可返回交集坐标。两个输入都应是“多边形列表”，即使只有一个多边形，也要写成 `list(pts)`。

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › dbPointArrayAnd
- [2] Virtuoso Studio Design Environment SKILL Reference › Point Array Functions
- [3] Virtuoso Layout Suite SKILL Reference › abeIslandIterator
- [4] Virtuoso Layout Suite SKILL Reference › Examination of ABE Layers
- [5] Virtuoso Layout Suite SKILL Reference › abeTileIterator › Examples
- [6] Virtuoso Studio Design Environment SKILL Reference › dbLayerAnd
- [7] Virtuoso Studio Design Environment SKILL Reference › dbLayerAnd › Examples
- [8] 团队 SKILL 脚本 › CreatePinsClipAreaCopyToBBox
- [9] 团队 SKILL 脚本 › CreatePinsClipRoutedCopyToBBox
- [10] Virtuoso Layout Suite SKILL Reference › abeLayerAnd
- [11] Virtuoso Layout Suite SKILL Reference › ABE Layers › Examples
- [12] Virtuoso Studio Design Environment SKILL Reference › geGetEditCellView

Agent 轨迹：
```
AGENT TOOL TRACE · 9 STEPS
#1 lookup_api
3ms
dbPointArrayAnd → 2 段 (official)
#2 lookup_api
4ms
abeIslandIterator → 4 段 (official)
#3 lookup_api
4ms
dbLayerAnd → 4 段 (official)
#4 lookup_api
2ms
abeLayerAnd → 2 段 (official)
#5 lookup_api
12ms
geGetEditCellView → 4 段 (official)
#6 lookup_api
3ms
abeInit → 4 段 (official)
#7 lookup_api
3ms
abeNewLayer → 4 段 (official)
#8 lookup_api
3ms
abeLayerFromCellView → 3 段 (official)
#9 lookup_api
2ms
abeDone → 4 段 (official)
```


Q015
问题：在 Virtuoso SKILL 中，instance 对象的 transform 属性表示什么含义，它包含哪些内容？

回答：
`inst~>transform` 描述实例的**放置变换**：它把实例所引用的 master cellview 中的局部坐标映射到**直接父 cellview** 的坐标系。它是一个按 `offset、orient、mag` 排列的列表：

- **`offset`（平移）**：master 原点 `(0,0)` 在父坐标系中的位置，不一定是实例包围框的左下角。
- **`orient`（朝向）**：表示旋转或镜像。例如 `"R0"` 表示不旋转，`"R90"` 表示逆时针旋转 90°，`"MX"` 表示关于 X 轴镜像。
- **`mag`（缩放倍率）**：`1.0` 表示不缩放。通用 SKILL 变换列表可省略此项，默认 `1.0`；OpenAccess 普通实例本身不支持非单位缩放。

例如，`list(10.0:20.0 "R90" 1.0)` 表示先绕 master 原点逆时针旋转 90°，再平移到父层：局部原点映射到 `(10,20)`，局部点 `(1,0)` 则映射到 `(10,21)`。

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › Database Access Function Argument Types
- [2] Virtuoso Studio Design Environment Adoption Guide › Instance Magnification Differences
- [3] Virtuoso Studio Design Environment SKILL Reference › geTransformUserBBox
- [4] Virtuoso Studio Design Environment SKILL Reference › dbInstQuery › Arguments
- [5] Virtuoso Studio Design Environment SKILL Reference › dbSteinerQuery › Arguments
- [6] Virtuoso Studio Design Environment SKILL Reference › dbRowQuery › Arguments
- [7] Virtuoso Studio Design Environment SKILL Reference › dbMarkerQuery › Arguments
- [8] Virtuoso Studio Design Environment SKILL Reference › dbShapeQuery › Arguments

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
883ms
[instance, transform, orientation, magnification] → 8 段 · hybrid
```


Q016
问题：How can SKILL code determine whether a cellview is a pcell?

回答：
Use `cv~>isParamCell` on a cellview database ID. It’s a read-only Boolean attribute: `t` means the cellview is a PCell; `nil` means it is not.

If you’re starting from an **instance** instead, test `inst~>master~>superMaster`. A non-`nil` result is the PCell definition (the supermaster) behind that instance; an ordinary instance returns `nil`.

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › dbIsFluidPcell
- [2] Virtuoso Studio Design Environment SKILL Reference › dbEvalParamCell
- [3] Virtuoso Parameterized Cell Reference › Pcell Super and Submaster Cells
- [4] Virtuoso Parameterized Cell Reference › Using the pcCellView Variable
- [5] 已核对技术案例 · IC23.1 › dbCreateParamInst 应传 supermaster 还是已有实例的 submaster
- [6] Virtuoso Layout Suite SKILL Reference › vfoGetProtocolClassName
- [7] Virtuoso Layout Suite SKILL Reference › vfoSetProtocolClassName
- [8] Virtuoso Parameterized Cell Reference › Working with Pcell IDE
- [9] Virtuoso Known Problems and Solutions › CCR 490865: incorrect library tech info after hierarchical copy
- [10] Virtuoso Studio Design Environment SKILL Reference › Cellview Attributes

Agent 轨迹：
```
AGENT TOOL TRACE · 3 STEPS
#1 search_kb
781ms
[cellView, superMaster, isParamCell, subMasters] → 8 段 · hybrid
#2 lookup_api
215ms
dbIsPCell → 0 段 (missing)
#3 lookup_api
127ms
isParamCell → 2 段 (mention)
```


Q017
问题：在 Virtuoso SKILL 中，如何获取某个库所关联 techfile 中全部 via 定义的名称列表？

回答：
在 CIW 中执行下面这一行，把 `"myLib"` 换成目标库名：

```skill
techGetTechFile(ddGetObj("myLib"))~>viaDefs~>name
```

返回值是该库所关联 techfile 中全部 via 定义的名称字符串列表，包括标准 via 和自定义 via。不需要打开版图。

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Technology Data SKILL Reference › techGetTechFile
- [2] 团队 SKILL 脚本 › lrhMaskGeoGetTechFile
- [3] 团队 SKILL 脚本 › lrhMaskBoolEnsureLpp
- [4] Virtuoso Layout Suite SKILL Reference › leCreateLayerField › Example
- [5] Virtuoso Studio Design Environment SKILL Reference › ddGetObj
- [6] Virtuoso Studio Design Environment SKILL Reference › ddGetObj › Description
- [7] Cadence Integrators Toolkit Database Reference › ddGetObj
- [8] Virtuoso Layout Suite SKILL Reference › viaFindTransitions › Example
- [9] Virtuoso Layout Suite SKILL Reference › lxComputeViaParams › Examples
- [10] Virtuoso Technology Data SKILL Reference › techID~>viaDefs
- [11] Virtuoso Technology Data SKILL Reference › techID~>viaDefs › Attributes
- [12] Virtuoso Technology Data SKILL Reference › techID~>viaVariants

Agent 轨迹：
```
AGENT TOOL TRACE · 3 STEPS
#1 lookup_api
6ms
techGetTechFile → 4 段 (official)
#2 lookup_api
8ms
ddGetObj → 4 段 (official)
#3 search_kb
1064ms
[viaDefs, techGetTechFile, ddGetObj, viaDef] → 8 段 · hybrid
```


Q018
问题：在 Virtuoso 中用 Layout XL 从原理图生成版图后，版图里只显示 pin 而不显示 pin 名称，应如何通过 displayPinNames 设置让 pin 名称显示出来？

回答：
**当前已打开的版图**：在 Layout XL 窗口中选择 **Options → Display**，勾选 **Pin Names**，点击 **Apply**，即可显示已有的 pin 名称。

要通过 `displayPinNames` 设置本次会话的默认值，在 CIW 执行：

```skill
envSetVal("layout" "displayPinNames" 'boolean t)
```

要让以后启动 Virtuoso 时也默认显示，在 `~/.cdsenv` 中添加或修改这一行：

```text
layout displayPinNames boolean t
```

如果勾选后仍然只看到 pin 图形，请检查生成版图时是否创建了 pin 名称的 **text display 或 label**。`displayPinNames` 只控制已有名称文本的可见性，不会创建标签。

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Relative Object Design User Guide › Setting the Pin Names Environment Variable in .cdsenv
- [2] Virtuoso Layout Suite XL: Basic Editing User Guide › displayPinNames
- [3] Virtuoso Layout Suite XL: Connectivity Driven Editing User Guide › Extra Pins in the Symbol or Layout Views
- [4] Virtuoso Layout Suite XL: Connectivity Driven Editing User Guide › Connectivity Source Preparation
- [5] Virtuoso Layout Suite XL: Basic Editing User Guide › Display Controls
- [6] Virtuoso Layout Suite XL: Basic Editing User Guide › drawInstancePinNames
- [7] Virtuoso Layout Suite XL: Connectivity Driven Editing User Guide › Pins and Pin Names in Layout XL
- [8] Virtuoso Relative Object Design User Guide › Displaying Pin Names in a Layout Window

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
4538ms
[displayPinNames, envSetVal, Layout XL, pin names] → 8 段 · hybrid
```


Q019
问题：Which SKILL function or environment variable can be used to check whether the Transparent Group (transparent) option in Display Options is enabled for the current Virtuoso layout window?

回答：
With the target layout window active, evaluate this in the CIW:

```skill
hiGetCurrentWindow()~>transparentGroup
```

`t` means **Transparent Group** is enabled; `nil` means it is disabled. The corresponding environment variable is `layout` / `transparentGroup`, but the window property gives the current window’s checkbox state.

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Layout Suite XL: Basic Editing User Guide › transparentGroup
- [2] Virtuoso Layout Suite XL: Basic Editing User Guide › keepCopiedInsideGroup
- [3] Virtuoso Design Planning and Analysis User Guide › Virtual Hierarchy Generation
- [4] Virtuoso Layout Suite XL: Basic Editing User Guide › Editing Group Contents by Using Transparent Group Mode
- [5] Virtuoso Layout Suite XL: Basic Editing User Guide › Display Controls
- [6] Virtuoso Layout Suite XL: Basic Editing User Guide › statusToolbarFields › Description

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
1166ms
[Transparent Group, transparent, Display Options, window] → 7 段 · hybrid
```


Q020
问题：在 Virtuoso Layout 中使用 Quick Align 命令时只能吸附到同一层的目标，应如何设置才能吸附到其他层的目标？

回答：
在 Layout 中启动 **Edit → Quick Align**，按 **F3** 打开选项，**取消勾选 `On Same Layer`**。这样吸附目标就不再限于参考对象所在的层。

也可以在 Quick Align 命令运行时右键，选择 **Snap to targets on all layers**。

**参考手册出处：**
- [1] Virtuoso Layout Suite XL: Basic Editing User Guide › Quick Align Shortcut Menu
- [2] Virtuoso Layout Suite XL: Basic Editing User Guide › quickAlignSameLayerTarget
- [3] Virtuoso Layout Suite XL: Basic Editing User Guide › Customizing Quick Align Settings
- [4] Virtuoso Layout Suite XL: Basic Editing User Guide › Aligning Edges and Centerlines with a Target Edge in Partial Selection Mode
- [5] Virtuoso Layout Suite XL: Basic Editing User Guide › Aligning Edges and Centerlines with a Target Edge in Full Selection Mode
- [6] Virtuoso Layout Suite XL: Basic Editing User Guide › Aligning Points with a Target Point › Aligning Points with a Target Point in Partial Selection Mode
- [7] Virtuoso Layout Suite XL: Basic Editing User Guide › Quick Align Form

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
1055ms
[Quick Align, Same Layer, snap, target layer] → 8 段 · hybrid
```


Q021
问题：如何让 deOpen 打开的窗口显示在最前面？

回答：
用 `hiRaiseWindow(win)`，其中 `win` 是 `deOpen` 返回的窗口 ID。例如打开版图时：

```skill
let((win)
  win = deOpen(list(nil 'libName "myLib" 'cellName "myCell" 'viewName "layout"))
  when(win
    hiRaiseWindow(win)
  )
)
```

把 `myLib` 和 `myCell` 换成实际名称。如果版图在标签页中，`hiRaiseWindow` 会激活该页，并把所在窗口提到前台。这是一次性前置，不是“始终置顶”。

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › deOpen
- [2] Virtuoso Studio Design Environment SKILL Reference › deOpen › Description
- [3] Virtuoso Studio Design Environment SKILL Reference › deOpen › Arguments
- [4] Virtuoso Known Problems and Solutions › CCR 522913: deOpen SKILL function does not work correctly with config view
- [5] Cadence User Interface SKILL Reference › hiRaiseWindow
- [6] Cadence User Interface SKILL Reference › hiRaiseWindow › Values Returned
- [7] Cadence User Interface SKILL Reference › hiRaiseTab
- [8] Cadence User Interface SKILL Reference › hiCreateSimpleMenu › Examples

Agent 轨迹：
```
AGENT TOOL TRACE · 2 STEPS
#1 lookup_api
10ms
deOpen → 4 段 (official)
#2 lookup_api
3ms
hiRaiseWindow → 4 段 (official)
```


Q022
问题：How can I get the log file name of the current Virtuoso process?

回答：
Use the SKILL function `hiGetLogFileName()` in the CIW. It returns the rooted path and filename of the current Virtuoso session log:

```skill
hiGetLogFileName()
```

To print it explicitly:

```skill
printf("%s\n" hiGetLogFileName())
```

This is the Virtuoso session log (usually `CDS.log`), not the Library Manager log.

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence User Interface SKILL Reference › hiGetLogFileName
- [2] Virtuoso Studio Design Environment User Guide › Saving and Renaming Log Files in Virtuoso Studio Design Environment
- [3] Cadence User Interface SKILL Reference › Log File Functions
- [4] Virtuoso MultiTech Framework User Guide › SiP DRC Checker Form
- [5] Virtuoso Studio Design Environment SKILL Reference › ddsGetLibManLogFileName
- [6] Virtuoso ADE SKILL Reference › relxDisplayResult
- [7] Virtuoso Glossary › Command Interpreter Window (CIW)

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
1192ms
[Virtuoso log file name, get log file, CIW log] → 8 段 · hybrid
```


Q023
问题：如何从技术文件（tf）中获取版图的制造格点（manufacturing grid）信息？

回答：
TF 中的全局制造格点定义在 `controls` 区段的 `mfgGridResolution` 子区段，例如：

```text
controls(
    mfgGridResolution(
        (0.000500)
    )
)
```

可以用 `techGetMfgGridResolution` 从技术数据库读取数值。若当前版图窗口已打开，可通过其 cellView 获取技术数据库 ID：

```skill
let((cv tfID grid)
  cv = geGetEditCellView()
  tfID = techGetTechFile(cv)
  grid = techGetMfgGridResolution(tfID)
  printf("Manufacturing grid: %L\n" grid)
)
```

这里的数值以微米为单位；示例中的 `0.000500` 即 `0.0005 μm`。如果要确认 TF 是否设置了全局制造格点，可用 `techIsMfgGridResolutionSet(tfID)`；它返回 `t` 或 `nil`。

注意：技术文件的 `layerRules` 中还可以通过 `mfgResolutions` 为特定层设置制造格点；要查看这些层级设置，可调用 `techGetLayerMfgResolutions(tfID)`。

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Technology Data SKILL Reference › techIsMfgGridResolutionSet
- [2] Virtuoso Technology Data SKILL Reference › techGetLayerMfgResolutions
- [3] Virtuoso Studio Design Environment Adoption Guide › Manufacturing Grid
- [4] Design Data Translators Reference › MANUFACTURINGGRID Statement
- [5] Virtuoso Technology Data SKILL Reference › techGetMfgGridResolution › Example
- [6] Virtuoso Technology Data SKILL Reference › techGetLayerMfgResolutions › Example
- [7] Cadence Integrators Toolkit Database Reference › techGetLayerMfgResolution
- [8] Virtuoso Technology Data ASCII Files Reference › Description

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
705ms
[manufacturing grid, techfile, techGetTechFile] → 8 段 · hybrid
```


Q024
问题：在 SKILL 中，如何查看一个已 load 的函数是在哪个 SKILL 文件中定义的？

回答：
最方便的方法是在 **SKILL IDE** 中查找：在 source code pane 里右键函数名，选 **Go To Source**，会跳到该函数定义处。前提是相关源码已在 SKILL IDE 中打开，或是在 IDE 开启后加载的。

如果函数只是已经 load 到当前会话、但源码没有在 IDE 中，SKILL 通常不会提供一个通用命令，直接反查该函数来自哪个文件。可按以下方式排查：

- 检查启动脚本、`load()` 调用及 `getSkillPath()` 返回的搜索路径，追踪函数定义文件。
- 如果加载时使用了相对路径，注意 `load()` 会按 SKILL path 搜索，可能需要结合加载日志或启动配置确认实际文件。

**参考手册出处：**
- [1] Cadence SKILL IDE User Guide › .tcov
- [2] 已核对技术案例 · IC23.1 › PCell 辅助函数会随 pcDefinePCell 编译进单元吗
- [3] Cadence SKILL IDE User Guide › Rule Definition Locations
- [4] Cadence SKILL IDE User Guide › Viewing Function Definitions
- [5] Cadence SKILL Language User Guide › Partitioning Your Source Code
- [6] Cadence SKILL IDE User Guide › How SKILL IDE Works
- [7] Cadence SKILL Language User Guide › Loading Your SKILL Source Code
- [8] Virtuoso Visualization and Analysis XL SKILL Reference › awvLoadSharedCustomFunctionsFile

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
1172ms
[SKILL function source file definition, get function source location, skill function origin] → 8 段 · hybrid
```


Q025
问题：在原理图中使用 create wire 时，如何设置默认的 wire 宽度？

回答：
原理图中 **Create → Wire → Wide** 的默认线宽由 `defWideWireWidth` 控制；窄线的默认宽度是 `0`。

设置方法：

- **当前绘线时更改**：执行 **Create → Wire → Wide**，按 **F3** 打开 Add Wire 表单，在 **Width** 中输入宽度。
- **修改默认宽线宽度**：在 `.cdsenv` 中设置，例如：

```text
schematic defWideWireWidth float 0.1
```

数值使用当前设计的用户单位；默认值为 `0.0625`。设置后重新启动 Virtuoso，或在当前会话中重新加载环境设置。

**参考手册出处：**
- [1] Virtuoso Schematic Editor User Guide › defWideWireWidth
- [2] Virtuoso Schematic Editor User Guide › Using Wire Draw, Width, and Route Options
- [3] Virtuoso Schematic Editor SKILL Functions Reference › schSnapToConn
- [4] Virtuoso Schematic Editor SKILL Functions Reference › schHiCreateWireStubs
- [5] Virtuoso Schematic Editor User Guide › Add Wire
- [6] Virtuoso Schematic Editor User Guide › Editor Options
- [7] Virtuoso Schematic Editor User Guide › autoWireStubBusTerms
- [8] Virtuoso Schematic Editor SKILL Functions Reference › schCreateWireLabel

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
1440ms
[Virtuoso Schematic Editor, Create Wire, wire width] → 8 段 · hybrid
```


Q026
问题：How can I use a SKILL function to replace the cellname (master) of the selected instances?

回答：
Use `dbRemasterAnyInst(inst newMasterCv)` on each selected instance. It requires the **new master cellview ID**, not just a cell-name string. The function returns `t` on success and `nil` on failure.

```skill
procedure(remasterSelectedInstances(libName cellName viewName)
  let((newMaster selected inst successCount failCount)
    newMaster = dbOpenCellViewByType(libName cellName viewName)
    unless(newMaster
      error("Could not open replacement master %s/%s/%s\n"
        libName cellName viewName)
    )

    selected = geGetSelSet()
    successCount = 0
    failCount = 0

    foreach(inst selected
      if(inst~>objType == "inst" then
        if(dbRemasterAnyInst(inst newMaster) then
          successCount = successCount + 1
        else
          failCount = failCount + 1
        )
      )
    )

    printf("Remastered: %d; failed: %d\n" successCount failCount)
    list(successCount failCount)
  )
)
```

Call it with your target library, cell, and view:

```skill
let(()
  remasterSelectedInstances("myLib" "newCell" "layout")
)
```

This changes only selected objects that are instances; other selected objects are skipped. Check that the replacement master’s pins and parameters are compatible with the existing instances before saving.

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Layout Suite SKILL Reference › mgCreateModgenAsLayout
- [2] Virtuoso Layout Suite SKILL Reference › apSnapInsts › Example
- [3] 团队 SKILL 脚本 › HLINGetInstNets
- [4] Virtuoso Studio Design Environment SKILL Reference › geClearIgnoreProp
- [5] Virtuoso Layout Suite SKILL Reference › lxUpdatePhysBinding
- [6] Virtuoso Studio Design Environment SKILL Reference › geGetSelSet
- [7] Virtuoso Layout Suite SKILL Reference › mgRotateLeftCB
- [8] Virtuoso Schematic Editor SKILL Functions Reference › schIgnore › Examples
- [9] Virtuoso Layout Suite SKILL Reference › Search and Replace Functions
- [10] Virtuoso Studio Design Environment SKILL Reference › dbRemasterAnyInst
- [11] Virtuoso Layout Suite XL: Basic Editing User Guide › Replacing Instances
- [12] Virtuoso Studio Design Environment SKILL Reference › dbGetAnyInstSwitchMaster

Agent 轨迹：
```
AGENT TOOL TRACE · 3 STEPS
#1 search_kb
991ms
[dbReplaceInstMaster, selected instances, geGetSelSet] → 8 段 · hybrid
#2 lookup_api
177ms
dbReplaceInstMaster → 0 段 (missing)
#3 search_kb
915ms
[dbReplaceInstMaster, dbOpenCellViewByType, master replacement] → 8 段 · hybrid
```


Q027
问题：SKILL 中 nconc 与 append 有什么区别？为什么用 nconc 拼接两个 list 后，第一个 list 也会被修改？

回答：
`append` 和 `nconc` 都能把列表接在一起，关键区别是**是否修改原列表**：

- `append` 会复制第一个列表的顶层 cons 单元，再把第二个列表接到副本末尾；原列表保持不变。
- `nconc` 是破坏性拼接：它把第一个列表末尾的 `cdr` 改为指向第二个列表，因此会修改原列表。它不复制列表单元，通常更省内存。

例如：

```skill
let((a b c)
  a = list(1 2)
  b = list(3 4)
  c = nconc(a b)
  ; c is (1 2 3 4)
  ; a is also (1 2 3 4)
  ; b is (3 4)
)
```

`a` 和 `c` 指向同一条列表链。`nconc` 改了 `a` 链表最后一个单元的 `cdr`，所以从 `a` 访问时也会看到拼接后的结果。第二个列表 `b` 本身没有被改写，但它的单元现在也属于从 `a` 可遍历到的链表。

如果需要保留原列表，用 `append`：

```skill
let((a b c)
  a = list(1 2)
  b = list(3 4)
  c = append(a b)
  ; c is (1 2 3 4)
  ; a is still (1 2)
)
```

注意：`nconc` 的修改会影响所有共享该列表链的变量；不要对可能共享的列表使用它。

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language User Guide › Appending Lists › The nconc Function
- [2] Cadence SKILL Language Reference › nconc
- [3] Cadence SKILL Language User Guide › List Manipulation
- [4] Cadence SKILL Language Reference › append › Description
- [5] Cadence SKILL Language User Guide › List Building › Iterative List Creation
- [6] 已核对工程要点 · EDA › SKILL 注释编码、列表拼接与常见 EDA 工程约定
- [7] Cadence SKILL Language Reference › append1

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
1168ms
[nconc, append, SKILL list] → 7 段 · hybrid
```


Q028
问题：SKILL 中计算 3.6*4.2-15.12 的结果为什么不等于零，应如何判断两个浮点数是否相等？

回答：
这是浮点数的**二进制表示精度**问题。十进制的 `3.6`、`4.2` 和 `15.12` 通常无法被二进制浮点数精确表示，因此计算结果可能带有极小的舍入误差；直接用 `==` 判断可能得到 `nil`。

应按需求设定容差，判断差值是否小于容差。例如，比较绝对误差：

```skill
let((a b tol)
  a = 3.6 * 4.2
  b = 15.12
  tol = 1e-9
  abs(a - b) < tol
)
```

这里容差 `1e-9` 只是示例，应根据数值单位和所需精度选择。若数值范围变化很大，可用相对误差；当参考值非零时，可判断 `abs(a-b)/abs(b) < tol`。注意比较接近零的值时，绝对容差通常更合适。

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language User Guide › Mixed-Mode Arithmetic › Comparing Floating-Point Numbers
- [2] Cadence SKILL Language User Guide › Mixed-Mode Arithmetic
- [3] Calibre SVRF Manual v2022.2 › Testing for Equality of Floating-Point Values
- [4] Cadence SKILL Language User Guide › Operators Are SKILL Functions
- [5] Virtuoso Visualization and Analysis XL User Guide › Performing Floating-Point Comparison
- [6] Cadence SKILL Language User Guide › Element Comparison
- [7] Calibre SVRF Manual v2022.2 › DRC Tolerance Factor NAR

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
1264ms
[SKILL floating point equality, equal tolerance comparison, floating point arithmetic] → 8 段 · hybrid
```


Q029
问题：What does the single quote ' do in SKILL, and why can '(1:2 3:4) not represent a bBox?

回答：
In SKILL, a leading single quote means **“do not evaluate this expression; return it as data.”** For example, `'a` returns the symbol `a`, and `'(f a b)` returns a list whose elements are `f`, `a`, and `b`—it does not call `f`.

`'(1:2 3:4)` is valid quoted data, but it is **not the usual SKILL bBox shape**. A bBox is a pair of corner points, each represented as an `(x y)` point:

```skill
((1.0 2.0) (3.0 4.0))
```

So the quoted literal form is:

```skill
'((1.0 2.0) (3.0 4.0))
```

The colon notation `1:2` is not SKILL’s point-pair syntax. A colon can appear in other SKILL contexts, but quoting it does not convert it into a coordinate pair or bBox.

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language Reference › quote
- [2] Cadence SKILL Language User Guide › Quoting to Prevent Evaluation
- [3] Cadence SKILL Language User Guide › Quoting to Prevent Evaluation › Try It Out
- [4] LEF/DEF 6.0 Language Reference › Character Information › Escaping Semantics for Quoted Property Strings
- [5] Calibre DESIGNrev Reference Manual › $L bbox
- [6] 人工问答 › 根据器件边界盒 (bBox) 自适应计算与调整 Label 高度的 SKILL 实现
- [7] Cadence Integrators Toolkit Database Reference › dbGetViaHeaderMasterBBox
- [8] Dracula Reference › BBOX › Example 4
- [9] Virtuoso Unified Custom Constraints User Guide › User-Defined Constraint Notes for Templates › Example of Creating User-Defined Constraint Notes for a Template
- [10] Calibre DESIGNrev Reference Manual › Examples

Agent 轨迹：
```
AGENT TOOL TRACE · 2 STEPS
#1 lookup_api
17ms
quote → 4 段 (official)
#2 search_kb
1109ms
[SKILL, quote, bBox, list] → 6 段 · hybrid
```


Q030
问题：在 SKILL 中，foreach(x list ...) 与 foreach(mapcar x list ...) 的区别是什么，尤其是二者的返回值有何不同？

回答：
普通形式：

```skill
foreach(x list
  body
)
```

逐个把 `list` 的元素赋给 `x`，每个元素都执行一次 `body`。**返回值是迭代用的原始列表 `list`**，与循环体最后一个表达式的值无关。常用于遍历并产生副作用，例如打印、计数或修改对象。

```skill
foreach(x '(1 2 3)
  x * 2
)
; => (1 2 3)
```

带 `mapcar` 的形式：

```skill
foreach(mapcar x list
  body
)
```

同样逐个遍历，但会收集每次循环体的结果，组成新列表返回；效果相当于把循环体写进 `mapcar` 的 `lambda` 中。

```skill
foreach(mapcar x '(1 2 3)
  x * 2
)
; => (2 4 6)
```

因此，关键区别是**返回值**：普通 `foreach` 返回输入列表；`foreach(mapcar ...)` 返回每轮循环体求值结果组成的列表。若想转换列表并保留每个元素对应的结果，用 `foreach(mapcar ...)`；若只想遍历执行操作，用普通 `foreach`。

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language User Guide › Using the map* Functions with the foreach Function
- [2] Cadence SKILL Language User Guide › The mapcar Function
- [3] Cadence SKILL Language Reference › foreach › Value Returned
- [4] Cadence SKILL Language Reference › foreach › Advanced Usage
- [5] Cadence SKILL Language User Guide › The foreach Function
- [6] Cadence SKILL Language User Guide › Computing the Intersection of Bounding Boxes
- [7] Cadence SKILL Language User Guide › Mapping and Qualifying

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
994ms
[foreach, mapcar, SKILL return value] → 8 段 · hybrid
```


Q031
问题：在 SKILL 中，在循环里把图形逐个加入 list 尾部时，应该用 append，还是用 tconc/lconc？

回答：
循环中逐个往 list 尾部加图形，**优先用 `tconc`**。它是为高效尾部追加单个元素设计的；`append`/`append1` 每次都要遍历并复制已有列表，列表越长，循环里反复使用越慢。

```skill
let((tc figs)
  tc = nil

  foreach(fig figList
    tc = tconc(tc fig)
  )

  figs = car(tc)
  figs
)
```

注意：`tconc` 的返回值是构造器结构，不是最终图形列表；循环结束后用 `car(tc)` 取出列表。若一次要追加一整段 list，用 `lconc`，它同样需要先用 `tconc` 初始化。 `append` 适合列表较短、非性能敏感或只拼接少量列表的场景。

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language Reference › lconc
- [2] Cadence SKILL Language User Guide › Appending Lists › The nconc Function
- [3] Cadence SKILL Language Reference › tconc
- [4] Cadence SKILL Language User Guide › Excessive Use of reverse and append
- [5] 团队 SKILL 脚本 › CreatePinsLabelRangeBuildMenu
- [6] Cadence SKILL Language Reference › append › Description
- [7] Cadence SKILL Language Reference › append1

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
1242ms
[SKILL append tconc lconc] → 8 段 · hybrid
```


Q032
问题：In Virtuoso, for an existing cell that needs arbitrary-angle rotation, should the cell content be rotated permanently or converted to a pcell that supports arbitrary-angle placement, and which function is used for each approach?

回答：
If you need the existing cell’s contents to be rotated permanently, use **`dbTransformCellView(cvId 1.0 angle)`**. It rotates the shapes in that cellview in place.

If you want to keep the source cell unchanged and place a version with an arbitrary angle, use **`dbCreateXformPCell(cvId libName)`**. It creates a PCell wrapper with `mag` and `angle` parameters, flattening and transforming the source cell’s shapes.

`pcDefinePCell` is the general function for defining your own PCell; the built-in wrapper approach for this use case is `dbCreateXformPCell`.

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › dbTransformCellView
- [2] Virtuoso Studio Design Environment SKILL Reference › Shape Transformation Functions
- [3] Virtuoso Parameterized Cell SKILL Reference › pcDefinePCell
- [4] Virtuoso Parameterized Cell SKILL Reference › pcDefinePCell › Arguments
- [5] 已核对技术案例 · IC23.1 › pcDefinePCell 的 nil 布尔参数为什么需要显式类型
- [6] Virtuoso Studio Design Environment SKILL Reference › dbCreateXformPCell
- [7] Virtuoso Layout Suite SKILL Reference › vfoRotateInstance
- [8] Spectre Circuit Simulator RF Analysis Library Reference › Library Structure
- [9] Virtuoso Layout Suite SKILL Reference › vfoRotateInstance › Example
- [10] Virtuoso Studio Design Environment SKILL Reference › ccMoveFig
- [11] Virtuoso Layout Suite SKILL Reference › vfoSupportsRotation
- [12] Calibre SVRF Manual v2022.2 › Layout Clone Rotated Placements

Agent 轨迹：
```
AGENT TOOL TRACE · 3 STEPS
#1 lookup_api
3ms
dbTransformCellView → 2 段 (official)
#2 lookup_api
9ms
pcDefinePCell → 4 段 (official)
#3 search_kb
1006ms
[arbitrary angle, rotate cellview, pcell placement] → 8 段 · hybrid
```


Q033
问题：在 SKILL 中用 fprintf(file "xxx") 向文件写入内容后，是否必须再调用 close(file)，内容才会真正写入文件？

回答：
是的，**如果要确保缓冲区中的内容写入文件，通常应在写完后调用 `close(file)`**。`fprintf` 写出的字符可能先留在输出缓冲区；关闭端口会排空缓冲区并释放文件端口。

如果还要继续保持文件打开，但希望立即写出缓冲内容，可以调用 `drain(file)`。文件仍在使用时，不要关闭它。

```skill
let((file)
  file = outfile("/tmp/example.txt")
  when(file
    fprintf(file "xxx")
    close(file)
  )
)
```

注意：`outfile` 可能因路径或权限问题返回 `nil`，写入前应检查端口是否成功打开。

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language User Guide › Writing Data to a File
- [2] Cadence SKILL Language User Guide › Opening and Closing Ports › Opening an Output Port to Write a File (outfile)
- [3] 团队 SKILL 脚本 › lrhMaskGeoWriteRuleFile
- [4] 团队 SKILL 脚本 › HLINDoExportFile
- [5] Cadence SKILL Language Reference › fprintf › Examples
- [6] OCEAN Reference › outfile

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
979ms
[fprintf, close, outfile, SKILL file] → 8 段 · hybrid
```


Q034
问题：在 SKILL 的 if 条件中，如何判断两个变量 a 和 b 是否相等，能否直接写 a=b？

回答：
判断相等用 `a == b`，等价于 `equal(a b)`。例如：`if(a == b then "same" else "different")`。

`a = b` 是**赋值**，不是比较。写在 `if` 条件里会把 `b` 的值赋给 `a`，再用这个值判断真假。SKILL 中只有 `nil` 为假，所以即使 `b` 是 `0`，也会走 `then` 分支。

**参考手册出处：**
- [1] Cadence SKILL Language Reference › equal
- [2] Cadence SKILL Language User Guide › Symbols
- [3] 团队 SKILL 脚本 › HLINGetInstNets
- [4] Cadence SKILL Language User Guide › Non-Destructive Operations › The remove Function
- [5] Cadence SKILL Language Reference › equal › Examples
- [6] Cadence SKILL Language User Guide › Element Comparison
- [7] Cadence SKILL Language Reference › nequal
- [8] Cadence SKILL Language User Guide › Operators Are SKILL Functions

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
1029ms
[equal, assignment, ==, if] → 8 段 · hybrid
```


Q035
问题：在 Virtuoso 技术文件中，layer-purpose pair 使用的 purpose 是由 Virtuoso 系统预定义的，还是由 techfile 中的 techPurposes 定义的？其中 drawing purpose 是否固定不变？

回答：
**两种来源都有。** `drawing` 是 Virtuoso 预定义的系统保留 purpose；PDK 也可以在 `techPurposes` 中定义自己的 purpose。即使 `techPurposes` 里没有列出 `drawing`，也可以引用它，不需要重新声明，系统也不会接受对它的重定义。

**固定的是 `drawing` 这个 purpose，不是每个 layer 的用途。** 例如，`techLayerPurposePriorities` 中的 `(M1 drawing)` 是把 `M1` 与已有的 `drawing` 配成一个 LPP，并指定其相对显示优先级，而不是在定义 `drawing`。同一个 `M1` 也可以与其他 purpose 配对，形成不同的 LPP。

**参考手册出处：**
- [1] Virtuoso Studio Design Environment Adoption Guide › Conversion of Technology File layerDefinitions Class
- [2] Virtuoso Known Problems and Solutions › CCR 1009703: DRD does not report violations between shapes drawn on user-defined purposes CCR 1000182: Checker does not check the spacing between Poly:drawing and Poly:dummy
- [3] Virtuoso Technology Data ASCII Files Reference › Technology File Structure
- [4] Virtuoso Technology Data ASCII Files Reference › Technology File Layer Definitions
- [5] Virtuoso Technology Data ASCII Files Reference › Example
- [6] Virtuoso Technology Data SKILL Reference › techCreateLP › Value Returned
- [7] Virtuoso Technology Data SKILL Reference › techCreateLP › Description
- [8] Virtuoso Technology Data User Guide › Working with the Rule Editor
- [9] Virtuoso Studio Design Environment Adoption Guide › How Programmers Can Access Data
- [10] Virtuoso Studio Design Environment Adoption Guide › For C and C++ Code, Use Cadence-Defined Constants and typedefs › Cadence-Defined Constants typedefs
- [11] Virtuoso Studio Design Environment Adoption Guide › Track Patterns
- [12] Virtuoso Unified Custom Constraints User Guide › Creating a Layer-Purpose Pair

Agent 轨迹：
```
AGENT TOOL TRACE · 2 STEPS
#1 search_kb
930ms
[techPurposes, drawing, reserved, purposeNumber] → 8 段 · hybrid
#2 search_kb
831ms
[oacDrawingPurpose, drawing, reserved, techPurposes] → 8 段 · hybrid
```


Q036
问题：SKILL 中 shell() 与 ipcBeginProcess() 在执行方式、返回值和与子进程交互方面有什么具体区别？

回答：
1. **执行方式**：`shell("cmd")` 通过 UNIX Bourne shell 执行命令；对前台命令，当前 SKILL 调用会等命令结束再继续。`ipcBeginProcess("cmd")` 异步启动子进程，不必等它结束就能执行下一条 SKILL 语句。

2. **返回值**：`shell()` 把退出状态转换为布尔值：退出码为 `0` 返回 `t`，非 `0` 返回 `nil`；它**不返回命令输出，也不保留具体退出码**。`ipcBeginProcess()` 返回 IPC 子进程句柄 `cid`，不是操作系统 PID，也不代表命令成功。实际退出码可由结束回调 `postFunc` 接收，或在子进程结束后用 `ipcGetExitStatus(cid)` 查询。

3. **与子进程交互**：`shell()` 不提供供 SKILL 后续读写的进程句柄；例如 `shell("hostname")` 成功时返回 `t`，而不是主机名。IPC 则可以用 `ipcWriteProcess(cid "input\n")` 写入子进程的 stdin，用 `dataHandler` 和 `errHandler` 分别接收 stdout 和 stderr。若未设置 `dataHandler`，可用 `ipcReadProcess(cid 0)` 非阻塞地读取已缓冲的输出；返回 `nil` 只表示这次没读到数据，不表示进程已结束。

**选用原则**：短命令、只关心成败，用 `shell()`；长任务、需要读取日志、发送输入或在结束时触发后续操作，用 `ipcBeginProcess()`。在 shell 命令末尾加 `&` 虽能让任务转到后台，但 `shell()` 返回的 `t` 不能证明后台任务最终成功，也不会变成 IPC 句柄。

**参考手册出处：**
- [1] Cadence Interprocess Communication SKILL Reference › ipcReadProcess
- [2] Cadence Interprocess Communication SKILL Reference › ipcReadProcess › Description
- [3] Cadence Interprocess Communication SKILL Reference › ipcReadProcess › Value Returned
- [4] Cadence SKILL Language Reference › help › Examples
- [5] Cadence Interprocess Communication SKILL Reference › ipcWriteProcess
- [6] Cadence Interprocess Communication SKILL Reference › ipcWriteProcess › Examples
- [7] Cadence Interprocess Communication SKILL Reference › ipcCloseProcess
- [8] Calibre RVE User's Manual › Commands to Open Results Databases from icc_shell and icc2_shell
- [9] Command-Line IP Selector (CLIPS) User Guide › CLIPS_VIRTUOSO_BOURNE_SHELL
- [10] Cadence SKILL Language Reference › sh, shell
- [11] Calibre Administrator's Guide › Exceeding a Shell’s File Descriptor Limit
- [12] Cadence Interprocess Communication SKILL Reference › ipcGetExitStatus

Agent 轨迹：
```
AGENT TOOL TRACE · 6 STEPS
#1 lookup_api
8ms
ipcReadProcess → 4 段 (official)
#2 lookup_api
2ms
ipcWriteProcess → 4 段 (official)
#3 lookup_api
26ms
shell → 4 段 (mention)
#4 lookup_api
3ms
ipcGetExitStatus → 4 段 (official)
#5 lookup_api
7ms
ipcBeginProcess → 4 段 (official)
#6 lookup_api
3ms
ipcWait → 4 段 (official)
```


Q037
问题：In Virtuoso, assigning cdf->test->display=t to change a CDF parameter's display attribute gives the error "cant modify attributes of effective cdf parameters", so what is the correct way to change this attribute?

回答：
Change `display` on the **base CDF**, then save it. `cdfGetCellCDF` and `cdfGetInstCDF` return an *effective* CDF: you can read the parameter’s `display` attribute there, but you can’t modify it there.

If `test` is defined in the cell’s base CDF, replace the library and cell names and run:

```skill
let((base)
  base = cdfGetBaseCellCDF(ddGetObj("myLib" "myCell"))
  unless(base && base->test
    error("Parameter 'test' is not defined in this cell's base CDF.\n")
  )
  base->test->display = "t"
  unless(cdfSaveCDF(base)
    error("Could not save the base CDF. Check write permission.\n")
  )
)
```

`"t"` is the display expression for **always show**; use `"nil"` for **always hide**. This changes the cell definition, not just one instance. If visibility should depend on another parameter, put that condition in the base CDF’s `display` expression instead.

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso ADE SKILL Reference › cdfGetUserCellCDF
- [2] Virtuoso ADE SKILL Reference › CDF Functions
- [3] Virtuoso ADE SKILL Reference › cdfSaveCDF
- [4] Cadence Integrators Toolkit Database Reference › cdfSaveCDF
- [5] Virtuoso Fluid Guard Ring Developer Guide › Adding or Modifying CDF Parameters
- [6] Virtuoso Schematic Editor User Guide › Using opticalLib to Create PDK (Virtuoso Photonics Option)
- [7] Virtuoso ADE SKILL Reference › cdfGetBaseCellCDF
- [8] Cadence Integrators Toolkit Database Reference › cdfGetBaseCellCDF
- [9] Virtuoso ADE SKILL Reference › cdfCopyCDF › Examples
- [10] 已核对技术案例 · IC23.1 › Base CDF、Cell CDF 和 Instance CDF 有什么区别
- [11] Virtuoso Studio Design Environment SKILL Reference › ddGetObj
- [12] Virtuoso Studio Design Environment SKILL Reference › ddGetObj › Description

Agent 轨迹：
```
AGENT TOOL TRACE · 5 STEPS
#1 lookup_api
2ms
cdfGetUserCellCDF → 2 段 (official)
#2 lookup_api
3ms
cdfSaveCDF → 4 段 (official)
#3 lookup_api
5ms
cdfGetBaseCellCDF → 4 段 (official)
#4 lookup_api
8ms
ddGetObj → 4 段 (official)
#5 search_kb
1088ms
[CDF, display, effective, base] → 8 段 · hybrid
```


Q038
问题：能否用 enterPath 等用户输入函数，实现类似正常画 path 时跟随鼠标移动的预览（橡皮筋）效果？

回答：
可以。**正常使用 `enterPath` 时就会有橡皮筋预览**：它会在用户输入路径点的过程中绘制预览线；确认点后继续预览下一段，结束后通过返回值或 `?doneProc` 回调取得点列表。

例如：

```skill
procedure(myEnterPath()
  let((points)
    points = enterPath(
      ?prompts list("Enter first point:" "Enter next point:")
      ?pathWidth 0.2
      ?pathStyle "flush"
      ?dontDraw nil
    )
    points
  )
)
```

`?dontDraw` 控制是否绘制橡皮筋线；设为 `nil` 即启用默认绘制。若传入 `?dontDraw t`，则不绘制。注意这只是交互预览线，不会自动创建版图中的 path；通常在 `enterPath` 返回点列表后，再用数据库或 ROD API 创建实际图形。

若你想预览的是**自定义几何图形**（例如随光标更新宽度、偏移或复杂截面），而不只是路径线段，`enterPath` 的内建橡皮筋未必能满足，需要用对应的交互回调或其他动态绘制机制实现。

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence User Interface SKILL Reference › enterPath
- [2] Cadence User Interface SKILL Reference › enterPath › Arguments
- [3] Cadence User Interface SKILL Reference › changeEnterFun › Arguments
- [4] Virtuoso Relative Object Design User Guide › Creating a Guard Ring
- [5] Cadence User Interface SKILL Reference › hiGetPoint

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
1138ms
[enterPath, hiGetPoint, rubberband, stretch] → 6 段 · hybrid
```


Q039
问题：Does SKILL have a break-like statement that exits only a loop rather than the whole function?

回答：
SKILL 没有只退出当前循环、再继续执行循环后代码的 `break` 语句。`return()` 只能用于 `prog`，会立即退出整个 `prog`；如果 `prog` 位于函数中，也就会结束该函数。

需要结束遍历但继续执行后续代码时，可以用标志控制循环：

```skill
procedure(findFirstEven(items)
  let((found item)
    found = nil

    foreach(item items
      unless(found
        when(numberp(item)
          when(evenp(item)
            found = item
          )
        )
      )
    )

    found
  )
)
```

这里用 `found` 记录第一个偶数；找到后后续迭代不再检查，遍历完成后函数返回该值。若没有匹配项则返回 `nil`。

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language User Guide › The foreach Function
- [2] Cadence SKILL Language User Guide › Using the exists Function to Avoid Explicit List Traversal
- [3] Cadence SKILL Language User Guide › The prog Function
- [4] 团队 SKILL 脚本 › CreatePinsLabelRangeCreateLeaf / CreatePinsLabelRangeRefreshMenu
- [5] Cadence SKILL Language Reference › return
- [6] Cadence SKILL Language User Guide › Syntax Differences › Extensions
- [7] Cadence SKILL Language User Guide › The return Function

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
1471ms
[SKILL break loop exit, SKILL prog return foreach] → 8 段 · hybrid
```


Q040
问题：在版图中，两个位于不同图层或不同实例层次的图形，如何用 SKILL 求它们相交区域的 bBox？

回答：
**关键是先把两个图形的 bBox 变换到同一个坐标系，再取两者矩形 bBox 的交集。** 图层不同不影响这一步；不同实例层次时，不能直接比较各自局部坐标系里的 bBox。

```skill
procedure(myBBoxIntersection(bBoxA bBoxB)
  let((xLo yLo xHi yHi)
    xLo = max(xCoord(car(bBoxA)) xCoord(car(bBoxB)))
    yLo = max(yCoord(car(bBoxA)) yCoord(car(bBoxB)))
    xHi = min(xCoord(cadr(bBoxA)) xCoord(cadr(bBoxB)))
    yHi = min(yCoord(cadr(bBoxA)) yCoord(cadr(bBoxB)))
    if(xLo < xHi && yLo < yHi then
      list(xLo:yLo xHi:yHi)
    else
      nil
    )
  )
)
```

返回值是交集 bBox；若没有面积交集，返回 `nil`。这里按**有面积重叠**处理，边或点仅接触时也返回 `nil`。若需要把边/点接触算作相交，可将 `<` 改为 `<=`。

- 若图形都在当前 cellview 顶层，直接把各自的 `fig~>bBox` 传给函数。
- 若图形在子实例中，先将子层 bBox 变换到共同坐标系。单层实例可用 `dbTransformBBox(fig~>bBox inst~>transform)`；多层次则需组合完整实例路径的变换。用 `dbGetOverlaps` 查询下层图形时，返回项可能是层次路径，`dbGetHierPathTransform(path)` 可取得路径变换，之后再变换相应的子层 bBox。
- 该结果是**两个包围盒的交集**，不一定是两个实际图形几何的精确交叠区域；对于斜边、多边形等非矩形图形，bBox 可能包含图形外部区域。

Virtuoso 语法通过

**参考手册出处：**
- [1] Calibre DESIGNrev Reference Manual › $L bbox
- [2] 人工问答 › 根据器件边界盒 (bBox) 自适应计算与调整 Label 高度的 SKILL 实现
- [3] Cadence Integrators Toolkit Database Reference › dbGetViaHeaderMasterBBox
- [4] Dracula Reference › BBOX › Example 4
- [5] 团队 SKILL 脚本 › GetInstParameters
- [6] 团队 SKILL 脚本 › CreatePinsPointBox / CreatePinsBBoxContainsPointP
- [7] Virtuoso Unified Custom Constraints User Guide › User-Defined Constraint Notes for Templates › Example of Creating User-Defined Constraint Notes for a Template
- [8] Virtuoso Studio Design Environment SKILL Reference › dbGetHierPathTransform
- [9] Virtuoso Studio Design Environment SKILL Reference › dbGetHierPathTransform › Value Returned
- [10] 已核对技术案例 · IC23.1 › dbGetHierPathTransform 与 dbGetInstTransform 是否包含末级实例变换
- [11] 团队 SKILL 脚本 › CreatePinsBuildLayerExtractionPlan
- [12] Virtuoso Studio Design Environment SKILL Reference › dbTransformBBox

Agent 轨迹：
```
AGENT TOOL TRACE · 4 STEPS
#1 search_kb
1198ms
[dbGetOverlaps, dbTransformBBox, bbox intersection, hierarchical geometry] → 8 段 · hybrid
#2 lookup_api
7ms
dbGetHierPathTransform → 4 段 (official)
#3 lookup_api
4ms
dbTransformBBox → 4 段 (official)
#4 lookup_api
4ms
dbGetOverlaps → 4 段 (official)
```


Q041
问题：在 Virtuoso 版图的层次化设计中，如何用 SKILL 从顶层 cellview 深入到底层，并抓取各层次中的 label？

回答：
从 `geGetWindowCellView()` 取得窗口显示的顶层，逐层扫描 `cv~>shapes` 中的 `"label"`，再沿 `inst~>master` 递归；即使正在 Edit In Place，起点也不会变成正在编辑的子层。

```skill
procedure(hLabWalk(cv path xf rows)
  let((child)
    foreach(fig cv~>shapes
      when(fig~>objType == "label"
        rows = cons(
          list(path fig~>theLabel fig~>lpp fig~>xy
               dbTransformPoint(fig~>xy xf))
          rows)
      )
    )

    foreach(inst cv~>instances
      when(inst~>objType == "inst"
        child = inst~>master
        if(child then
          rows = hLabWalk(
            child
            strcat(path "/" inst~>name)
            dbConcatTransform(inst~>transform xf)
            rows)
        else
          warn("Missing master: %s/%s\n" path inst~>name)
        )
      )
    )
    rows
  )
)

procedure(hLabCollect(cv)
  unless(cv error("No layout cellview.\n"))
  reverse(hLabWalk(cv cv~>cellName list(0.0:0.0 "R0" 1.0) nil))
)

let((rows)
  rows = hLabCollect(geGetWindowCellView())
  foreach(row rows printf("%L\n" row))
  printf("%d labels\n" length(rows))
)
```

每条结果依次是 **实例路径、label 文字、层/用途（LPP）、本层锚点、顶层锚点**。例如，`("TOP/I0" "VDD" ("M1" "label") (1.0 2.0) (8.0 21.0))` 表示文字 `VDD` 在子层的锚点是 `(1, 2)`，映射到顶层后是 `(8, 21)`。

坐标换算的关键是 `dbConcatTransform(inst~>transform xf)`：**先从子层到父层，再从父层到顶层**。同一个 master 被放置多次时，脚本按实例路径分别记录，不会因共用 master 而漏掉不同位置的 label。

此脚本只读，无需 flatten；范围是普通实例中的数据库 `label`，不包含 `textDisplay`，也不逐行逐列展开 mosaic 阵列。

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › geGetEditCellView
- [2] Virtuoso MultiTech Framework User Guide › Example
- [3] Virtuoso Layout Suite SKILL Reference › mptSetLayerColoringMethod › Examples
- [4] Virtuoso Studio Design Environment SKILL Reference › dbGetInstTransform › Examples
- [5] Virtuoso Studio Design Environment SKILL Reference › dbConcatTransform
- [6] Virtuoso Studio Design Environment SKILL Reference › dbConcatTransform › Examples
- [7] 已核对技术案例 · IC23.1 › dbConcatTransform 的两个变换按什么顺序执行
- [8] Cadence Integrators Toolkit Database Reference › dbConcatTransform
- [9] Virtuoso Studio Design Environment SKILL Reference › dbTransformPoint
- [10] Cadence Integrators Toolkit Database Reference › dbTransformPoint
- [11] 团队 SKILL 脚本 › CreatePinsCopiedViaValidP
- [12] 团队 SKILL 脚本 › CreatePinsInvertTransform

Agent 轨迹：
```
AGENT TOOL TRACE · 7 STEPS
#1 lookup_api
20ms
geGetEditCellView → 4 段 (official)
#2 lookup_api
5ms
dbConcatTransform → 4 段 (official)
#3 lookup_api
5ms
dbTransformPoint → 4 段 (official)
#4 search_kb
1040ms
[theLabel, instances, master, shapes] → 8 段 · hybrid
#5 lookup_api
6ms
geGetWindowCellView → 4 段 (official)
#6 check_skill
146ms
syntax → PASS
#7 search_kb
942ms
[mosaicInst, instances, mosaic, objType] → 8 段 · hybrid
```


Q042
问题：When an instance is placed with MX orientation and an internal label has MXR90 orientation, how should the label be copied to the parent cellview so that it exactly overlaps its original position and orientation?

回答：
Copy the label from the instance master into the parent cellview using **only the instance’s transform**:

```skill
dbCopyFig(label inst~>cellView inst~>transform)
```

`label` already has its local `MXR90` orientation. The instance transform places the label’s anchor at the correct parent coordinate and applies `MX` to its existing orientation, giving **`R270`** in the parent. Don’t pass `R270` as the copy transform; it’s the result, not the transform to apply.

Virtuoso 试跑通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › dbConcatTransform
- [2] Virtuoso Studio Design Environment SKILL Reference › dbConcatTransform › Examples
- [3] 已核对技术案例 · IC23.1 › dbConcatTransform 的两个变换按什么顺序执行
- [4] Cadence Integrators Toolkit Database Reference › dbConcatTransform
- [5] Virtuoso Studio Design Environment SKILL Reference › dbTransformPoint
- [6] Cadence Integrators Toolkit Database Reference › dbTransformPoint
- [7] 团队 SKILL 脚本 › CreatePinsCopiedViaValidP
- [8] 团队 SKILL 脚本 › CreatePinsInvertTransform
- [9] Virtuoso Studio Design Environment SKILL Reference › dbCopyFig
- [10] Virtuoso Studio Design Environment SKILL Reference › dbCopyFig › Arguments
- [11] Cadence Integrators Toolkit Database Reference › dbCopyFig

Agent 轨迹：
```
AGENT TOOL TRACE · 4 STEPS
#1 lookup_api
2ms
dbConcatTransform → 4 段 (official)
#2 lookup_api
2ms
dbTransformPoint → 4 段 (official)
#3 lookup_api
6ms
dbCopyFig → 4 段 (official)
#4 check_skill
146ms
run → PASS
```


Q043
问题：若要用 SKILL 读取一个未在当前 cds.lib 中定义的外部库里的 layout 数据，应如何先让该库在当前会话中可见，再打开对应的 cellview？

回答：
`dbOpenCellViewByType` 的第一个参数应是**已注册的逻辑库名或库 ID**，不是磁盘路径。若只想让外部库在本次会话可见，不必改工程的 `cds.lib`。

**1. 准备一份临时库定义文件**，例如 `/work/session/cds.lib`：

```text
INCLUDE /work/project/cds.lib
DEFINE extLib /data/ip/extLib
```

第一行保留当前工程和 PDK 的库映射；第二行指向外部库的**根目录**，不是 `cell/layout` 子目录。若外部库已有自己的 `cds.lib`，第二行也可以改为 `INCLUDE /data/ip/cds.lib`，随后使用该文件中定义的库名。

**2. 在 CIW 中切换定义文件、刷新库列表，再只读打开 layout：**

```skill
let((defs libName cellName libId cv)
  defs = "/work/session/cds.lib"
  libName = "extLib"
  cellName = "TOP"

  unless(ddSetForcedLib(defs)
    error("Invalid library definition file: %s\n" defs))
  unless(ddUpdateLibList()
    error("Cannot refresh library list from %s\n" defs))

  libId = ddGetObj(libName)
  unless(libId
    error("Library is not visible: %s\n" libName))
  cv = dbOpenCellViewByType(libId cellName "layout" "maskLayout" "r")
  unless(cv
    error("Cannot open %s/%s/layout for read\n" libName cellName))

  printf("Layout bounding box: %L\n" cv~>bBox)
  dbClose(cv)
)
```

关键是 **`ddSetForcedLib` 只切换定义文件，`ddUpdateLibList()` 才刷新会话中的库列表**。若希望永久保留映射，直接把 `DEFINE` 加到工程 `cds.lib`，跳过 `ddSetForcedLib`，从刷新步骤开始即可。

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › dbOpenCellViewByType
- [2] Virtuoso Studio Design Environment SKILL Reference › dbOpenCellViewByType › Arguments
- [3] 已核对技术案例 · IC23.1 › dbOpenCellViewByType 的 r、a、w、s 模式有什么区别
- [4] Virtuoso Studio Design Environment SKILL Reference › ddSetForcedLib
- [5] Virtuoso Studio Design Environment SKILL Reference › ddGetForcedLibEx › Related Topics
- [6] Virtuoso Studio Design Environment SKILL Reference › ddGetForcedLib
- [7] Virtuoso Studio Design Environment SKILL Reference › ddSetForcedLibEx
- [8] Virtuoso Studio Design Environment SKILL Reference › ddGetObj
- [9] Virtuoso Studio Design Environment SKILL Reference › ddGetObj › Description
- [10] Cadence Integrators Toolkit Database Reference › ddGetObj
- [11] Virtuoso Studio Design Environment SKILL Reference › ddCreateLib
- [12] Virtuoso Studio Design Environment SKILL Reference › ddCreateLib › Description

Agent 轨迹：
```
AGENT TOOL TRACE · 8 STEPS
#1 lookup_api
25ms
dbOpenCellViewByType → 4 段 (official)
#2 lookup_api
4ms
ddSetForcedLib → 4 段 (official)
#3 lookup_api
12ms
ddGetObj → 4 段 (official)
#4 lookup_api
6ms
ddCreateLib → 4 段 (official)
#5 lookup_api
3ms
dbClose → 4 段 (official)
#6 lookup_api
7ms
ddUpdateLibList → 4 段 (official)
#7 search_kb
4444ms
[temporary library, cds.lib, ddUpdateLibList, DEFINE] → 6 段 · bm25
#8 search_kb
2593ms
[cds.lib, INCLUDE, DEFINE, library definition] → 7 段 · bm25
```


Q044
问题：在 Virtuoso 版图中，如何用 SKILL 脚本从顶层向下搜索所有层次中的 M1 层图形，并把它们改为 M2 层？

回答：
; Save as relayer.il. Exit Edit In Place and activate the top layout.
; In the CIW:
;   load("relayer.il")
;   usrRelayerHierarchy()                         ; Preview only
;   usrRelayerHierarchy(t)                        ; Apply and save
;
; By default, only the top design library is edited. To include another:
;   usrRelayerHierarchy(nil list("myBlocks"))     ; Preview both libraries
;   usrRelayerHierarchy(t list("myBlocks"))       ; Apply the same scope
;
; Back up the design and save pending edits before applying.
; Editing a shared master affects every design that references it.
; Each cellview is saved separately; there is no hierarchy-wide rollback.
; PCell subtrees are skipped. Vias are not moved or regenerated.

procedure(usrRelayerHierarchy(@optional (commit nil) (extraLibs nil))
  let((src dst top libs pending seen cv tag child hits tf
       editCv openedHere count total)

    src = "M1" ; Match all purposes on this layer.
    dst = "M2" ; Keep the original purpose of each shape.

    top = geGetEditCellView()
    unless(top && top~>cellViewType == "maskLayout"
      error("Activate the top layout before running this procedure.\n")
    )

    libs = cons(top~>libName extraLibs)
    pending = list(top)
    seen = makeTable("usrRelayerSeen" nil)
    total = 0
    printf("Root: %s/%s/%s; editable libraries: %L\n"
      top~>libName top~>cellName top~>viewName libs)

    while(pending
      cv = car(pending)
      pending = cdr(pending)

      unless(seen[cv]
        seen[cv] = t
        tag = sprintf(nil "%s/%s/%s" cv~>libName cv~>cellName cv~>viewName)

        if(cv~>superMaster || cv~>isParamCell then
          printf("SKIP PCell subtree: %s\n" tag)
        else
          ; Follow masters, not individual placements of their shapes.
          foreach(inst cv~>instances
            child = inst~>master
            if(child then
              unless(seen[child] pending = cons(child pending))
            else
              warn("Unresolved instance %L in %s\n" inst~>name tag)
            )
          )
          foreach(arr cv~>mosaics
            foreach(inst arr~>instanceList
              child = inst~>master
              if(child then
                unless(seen[child] pending = cons(child pending))
              else
                warn("Unresolved mosaic member in %s\n" tag)
              )
            )
          )

          hits = setof(fig cv~>shapes fig~>layerName == src)
          when(hits
            if(member(cv~>libName libs) then
              tf = techGetTechFile(cv~>lib)
              unless(tf && techGetLayerNum(tf dst)
                error("Target layer %s is undefined for %s\n" dst tag)
              )

              if(commit then
                editCv = cv
                openedHere = nil
                unless(member(cv~>mode list("a" "w"))
                  editCv = dbOpenCellViewByType(cv~>libName cv~>cellName cv~>viewName nil "a")
                  unless(editCv error("Cannot open for edit: %s\n" tag))
                  openedHere = t
                )
                unwindProtect(
                  progn(
                    unless(member(editCv~>mode list("a" "w"))
                      error("Cellview is not writable: %s\n" tag)
                    )
                    hits = setof(fig editCv~>shapes fig~>layerName == src)
                    count = length(hits)
                    foreach(fig hits
                      fig~>layerName = dst
                    )
                    unless(dbSave(editCv) error("Save failed: %s\n" tag))
                    printf("SAVED %s: %d shapes\n" tag count)
                  )
                  when(openedHere dbClose(editCv))
                )
              else
                count = length(hits)
                printf("MATCH %s: %d shapes\n" tag count)
              )
              total = total + count
            else
              printf("SKIP library outside edit list: %s (%d shapes)\n"
                tag length(hits))
            )
          )
        )
      )
    )

    if(commit then
      printf("Saved: %d shapes. Check pins and vias, then run DRC/LVS.\n" total)
    else
      printf("Preview: %d shapes in scope. No changes made.\n" total)
    )
    total
  )
)

Virtuoso 语法通过
注：usrRelayerHierarchy 未在本地官方手册核实，请按环境确认。

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › dbClose
- [2] Cadence Integrators Toolkit Database Reference › dbClose
- [3] 团队 SKILL 脚本 › HLINCollectInstInfo
- [4] Virtuoso Studio Design Environment SKILL Reference › phoDrawPhotoDiodeBBSymbol
- [5] Virtuoso Technology Data SKILL Reference › techGetLayerNum
- [6] Cadence Integrators Toolkit Database Reference › techGetLayerNum
- [7] 团队 SKILL 脚本 › lrhMaskBoolEnsureLpp
- [8] Virtuoso Layout Suite SKILL Reference › weGetAdjustedWidthForTracks › Example 2
- [9] Virtuoso Studio Design Environment SKILL Reference › dbOpenCellViewByType
- [10] Virtuoso Studio Design Environment SKILL Reference › dbOpenCellViewByType › Arguments
- [11] 已核对技术案例 · IC23.1 › dbOpenCellViewByType 的 r、a、w、s 模式有什么区别
- [12] Virtuoso Studio Design Environment SKILL Reference › geGetEditCellView

Agent 轨迹：
```
AGENT TOOL TRACE · 13 STEPS
#1 lookup_api
6ms
dbClose → 4 段 (official)
#2 lookup_api
10ms
techGetLayerNum → 4 段 (official)
#3 lookup_api
10ms
dbOpenCellViewByType → 4 段 (official)
#4 lookup_api
44ms
geGetEditCellView → 4 段 (official)
#5 lookup_api
10ms
dbSave → 4 段 (official)
#6 lookup_api
9ms
techGetTechFile → 4 段 (official)
#7 search_kb
1176ms
[instHeaders, superMaster, lpp, mosaics] → 8 段 · hybrid
#8 search_kb
1891ms
[isParamCell, superMaster, cellViewType] → 8 段 · hybrid
#9 search_kb
2258ms
[layerName, Shape Attributes, lpp] → 8 段 · hybrid
#10 check_skill
160ms
syntax → PASS
#11 search_kb
1165ms
[superMaster, isParamCell, subMaster] → 8 段 · hybrid
#12 search_kb
3311ms
[Rectangle Attributes, lpp, layerName] → 8 段 · hybrid
#13 search_kb
3556ms
[instanceMasters, CellView Attributes, isParamCell] → 8 段 · bm25
```


Q045
问题：When creating 45-degree diagonal path segments with dbCreatePathSeg (originally misspelled as dpCreatePathSeg), some points fall off the manufacturing grid; how can this be solved?

回答：
先查两处：一是起点和终点是否都在工艺制造网格上，且横、纵坐标变化量的绝对值相等；二是报错点是否其实是端帽的角点。中心线端点在格上，不代表轮廓角点也在格上。

对于**两端截断、宽度对称**的四十五度线段，每个端帽角点相对中心线端点的横、纵偏移量，都是实际垂直线宽除以 \(2\sqrt{2}\)。因此应先把这个偏移量选成制造网格步长的整数倍，再用它的 **四倍**作为创建函数的宽度参数。若目标线宽是最小允许值，偏移量要向上取整，不能向下舍入。

例如，制造网格为 **0.005 微米**，要求实际线宽不小于 **0.14 微米**，则横、纵偏移量取 **0.05 微米**，创建时传入宽度 **0.20 微米**，得到的实际线宽约为 **0.1414 微米**。这样，两端在格上时，四个角点也都在格上。

若报错只出现在**多段连接处**，应检查连接后的实际轮廓，而不是逐个吸附角点。交互布线时可选用线段模式并启用制造网格吸附，让布线器处理接头端型，避免独立移动角点破坏四十五度边。

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › dbCreatePathSeg
- [2] Virtuoso Studio Design Environment SKILL Reference › dbCreatePathSeg › Arguments
- [3] Cadence Integrators Toolkit Database Reference › dbCreatePathSeg › Return Values
- [4] Virtuoso Studio Design Environment SKILL Reference › dbCreatePathSeg › Examples
- [5] Calibre SVRF Manual v2022.2 › DRC Boolean Nosnap45
- [6] Virtuoso Interactive and Assisted Routing User Guide › Creating a Diagonal Wire
- [7] 团队 SKILL 脚本 › CreatePinsCreateClippedPathSegCandidate
- [8] Virtuoso Layout Suite XL: Basic Editing User Guide › Snapping
- [9] LEF/DEF 5.8 Language Reference › Styles › 45-Degree Routing Without Styles
- [10] LEF/DEF 6.0 Language Reference › Special Nets › Default Style for 45-Degree Routing
- [11] Virtuoso Layout Suite SKILL Reference › weGetPathSegWidth
- [12] Virtuoso Layout Suite SKILL Reference › weSetPathSegWidth

Agent 轨迹：
```
AGENT TOOL TRACE · 5 STEPS
#1 lookup_api
25ms
dbCreatePathSeg → 4 段 (official)
#2 search_kb
1632ms
[dbCreatePathSeg, offgrid, diagonal, manufacturing] → 8 段 · hybrid
#3 search_kb
2803ms
[oaPathSeg, diagonal units, sqrt, width] → 8 段 · hybrid
#4 check_skill
586ms
run → PASS
#5 lookup_api
4296ms
weCreatePathSeg → 0 段 (missing)
```


Q046
问题：脚本中硬编码的金属层名在换工艺后失效，能否在 .cdsinit 中定义变量来区分不同工艺下的金属层，或者有没有更通用的获取金属层的方法？

回答：
可以。建议让 `.cdsinit` **加载查询函数或工艺映射**，不要在启动时把“当前 M1”存成一个全局变量：同一 Virtuoso 会话里可以打开不同工艺的版图，切换窗口后，这个变量不会自动更新。

**如果要枚举金属层**，直接查目标 cellview 的技术库，不必猜层名。`techGetLayerFunctions` 返回 `(层名 功能 掩膜号)`，筛选功能为 `"metal"` 的条目即可：

```skill
procedure(myMetalLayerNames(cv)
  let((tf rows)
    unless(cv
      error("Pass a layout cellview.\n")
    )
    tf = techGetTechFile(cv~>lib)
    unless(tf
      error("No technology database for library %s.\n" cv~>libName)
    )
    rows = techGetLayerFunctions(tf)
    foreach(mapcar row setof(entry rows cadr(entry) == "metal")
      car(row)
    )
  )
)
```

把函数放进 `.cdsinit` 或由它加载的 `.il` 文件。打开版图后，在 CIW 执行 `myMetalLayerNames(geGetEditCellView())`；批处理时直接传脚本正在处理的 `cv`。如果结果为空或缺层，检查 PDK 的 layer function：未标注的层会显示为 `"unknown"`，不会被选中。

**如果脚本要画在“第一层金属”或“顶层厚金属”上**，不要把上述列表的第一项或最后一项直接当答案。`"metal"` 说明材料类型，不保证列表顺序就是布线堆叠顺序。这种情况更适合在配置里维护 **技术库＋堆叠选项 → 逻辑角色 → 实际 layer-purpose pair** 的映射，例如让 `route1` 在一个工艺中对应 `("M1" "drawing")`，在另一个工艺中对应 `("Metal1" "drawing")`。脚本只引用 `route1`，遇到未配置的工艺就报错，而不是猜一层继续画。

如果只想交互查看**当前窗口工艺定义的布线层**，可直接执行 `ciGetRoutingLayers()`。它与“金属层”不是同一概念：返回值也可能包含 `Poly`。

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Unified Custom Constraints SKILL Reference › cstGetDefaultConstraintGroupName
- [2] Virtuoso Unified Custom Constraints SKILL Reference › cstGetDefaultConstraintGroupName › Value Returned
- [3] Virtuoso Unified Custom Constraints SKILL Reference › cstGetDefaultConstraintGroupName › Example
- [4] Virtuoso Unified Custom Constraints SKILL Reference › Constraint Group Functions
- [5] Virtuoso Technology Data SKILL Reference › techGetLayerFunctions
- [6] Virtuoso Technology Data SKILL Reference › techGetLayerFunction
- [7] 团队 SKILL 脚本 › lrhMaskGeoListLppKeys
- [8] Virtuoso Unified Custom Constraints SKILL Reference › ciGetRoutingLayers
- [9] Virtuoso Technology Data SKILL Reference › techGetLayerName
- [10] Virtuoso Layout Suite SKILL Reference › lceAddSimpleStopLayers › Example
- [11] Virtuoso Interactive and Assisted Routing User Guide › Customizing Multi-Layer Bus Transition › Example2
- [12] Virtuoso Interactive and Assisted Routing User Guide › Customizing Multi-Layer Bus Transition › Example 3

Agent 轨迹：
```
AGENT TOOL TRACE · 6 STEPS
#1 lookup_api
5ms
cstGetDefaultConstraintGroupName → 4 段 (official)
#2 lookup_api
4ms
techGetLayerFunctions → 4 段 (official)
#3 lookup_api
3ms
techGetLayerName → 4 段 (official)
#4 lookup_api
29ms
geGetEditCellView → 4 段 (official)
#5 lookup_api
15ms
techGetTechFile → 4 段 (official)
#6 lookup_api
4ms
ciGetRoutingLayers → 3 段 (official)
```


Q047
问题：如何用 SKILL 新建一个 tech 库（而不是修改已有 tech 库），并在新库中加载 techfile？

回答：
先用 `ddCreateLib` 新建库，**不要把它 attach 到已有工艺库**。然后用 `techOpenTechFile` 以 `"a"` 模式在新库中创建本地技术数据库，用 `tcLoadTechFile` 编译 ASCII `.tf`，最后用 `techSaveTechFile` 保存到磁盘。

在 CIW 中运行下面这段，把开头三项换成实际值。`libDir` 是**要新建的库目录**，不是父目录；请使用绝对路径，并确保父目录已存在且可写。

```skill
let((libName libDir tfPath techId)
  ; Set the new library name, new directory, and input ASCII file.
  libName = "myTech"
  libDir  = "/work/project/myTech"
  tfPath  = "/work/project/source/myTech.tf"

  when(ddGetObj(libName)
    error("Library already exists: %s\n" libName)
  )
  when(isFileName(libDir)
    error("Target path already exists: %s\n" libDir)
  )
  unless(isFile(tfPath) && isReadable(tfPath)
    error("Cannot read ASCII technology file: %s\n" tfPath)
  )

  unless(ddCreateLib(libName libDir)
    error("Cannot create library: %s\n" libName)
  )
  techId = techOpenTechFile(libName "tech" "a")
  unless(techId
    error("Cannot open technology database for %s\n" libName)
  )

  unwindProtect(
    progn(
      unless(techId~>libName == libName
        error("Refusing to modify attached library: %s\n" techId~>libName)
      )
      unless(tcLoadTechFile(techId tfPath)
        error("Technology file compilation failed: %s\n" tfPath)
      )
      unless(techSaveTechFile(techId)
        error("Cannot save technology database for %s\n" libName)
      )
    )
    techCloseTechFile(techId)
  )
  printf("Technology library %s saved in %s\n" libName libDir)
)
```

`techId~>libName` 检查的是**实际打开的技术数据库属于哪个库**。如果环境自动把新库绑定到了某个 PDK，脚本会在编译前停止，不会把 `.tf` 写进 PDK。若编译失败，新建的库仍可能保留；重跑时脚本会拒绝覆盖它。

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › ddGetObj
- [2] Virtuoso Studio Design Environment SKILL Reference › ddGetObj › Description
- [3] Cadence Integrators Toolkit Database Reference › ddGetObj
- [4] Virtuoso Studio Design Environment SKILL Reference › ddCreateLib
- [5] Virtuoso Studio Design Environment SKILL Reference › ddCreateLib › Description
- [6] 团队 SKILL 脚本 › lrhMaskBooleanRegressionSmoke
- [7] Cadence Integrators Toolkit Database Reference › techGetObjTechFile
- [8] Virtuoso Technology Data User Guide › Generating a New Technology Library
- [9] Virtuoso Technology Data User Guide › Reusing Technology Data to Build a New Technology Library
- [10] Virtuoso Technology Data User Guide › Compiling an ASCII Technology File into a Technology Database (Library)
- [11] Virtuoso Technology Data User Guide › Creating an ASCII File from a Technology Library to Edit and Load Changes
- [12] Cadence Library Manager User Guide › Compiling an ASCII Technology File

Agent 轨迹：
```
AGENT TOOL TRACE · 13 STEPS
#1 lookup_api
15ms
ddGetObj → 4 段 (official)
#2 lookup_api
975ms
techLoadTechFile → 0 段 (missing)
#3 lookup_api
4ms
ddCreateLib → 4 段 (official)
#4 lookup_api
126ms
techCompileTechFile → 0 段 (missing)
#5 search_kb
572ms
[techLoadTechFile, techOpenTechFile, ddCreateLib, ASCII] → 8 段 · hybrid
#6 lookup_api
2ms
tcLoadTechFile → 4 段 (official)
#7 lookup_api
4ms
techOpenTechFile → 4 段 (official)
#8 lookup_api
268ms
fileExists → 0 段 (missing)
#9 lookup_api
128ms
techLoadTechFileFromFile → 0 段 (missing)
#10 lookup_api
3ms
techCloseTechFile → 4 段 (official)
#11 lookup_api
5ms
isReadable → 4 段 (official)
#12 lookup_api
2ms
techSaveTechFile → 4 段 (official)
#13 lookup_api
7ms
isFile → 4 段 (official)
```


Q048
问题：在 Virtuoso 中如何用 SKILL 获取一个 MOS 管实例的各个端口所连接的 net 名称？

回答：
在原理图里，`inst~>instTerms` 是实例的端口连接记录。对每条记录 `it`，`it~>term~>name` 是端口名，`it~>net~>name` 是该端口在**当前层级**连接的 net 名。

先对原理图做 **Check and Save**，再只选中一个 MOS 实例，在 CIW 执行下面的代码。它按端口名匹配，不依赖 D/G/S/B 的排列顺序，也不会漏掉没有连接记录的显式端口。

```skill
let((sel inst)
  sel = geGetSelSet()
  inst = car(sel)
  unless(length(sel) == 1 && inst~>objType == "inst"
    error("Select exactly one MOS instance.\n")
  )
  foreach(mapcar pinTerm inst~>master~>terminals
    let((it)
      it = car(exists(conn inst~>instTerms
        conn~>term~>name == pinTerm~>name
      ))
      list(pinTerm~>name when(it && it~>net it~>net~>name))
    )
  )
)
```

返回示例：`(("D" "out") ("G" "vin") ("S" "vss!") ("B" "vss!"))`。若某项为 `("B" nil)`，表示数据库中没有查到该显式 B 端口对应的 net；若器件符号本身只有三个端口，结果中不会额外出现 B。

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › geGetSelSet
- [2] Virtuoso Studio Design Environment SKILL Reference › dbLayerAnd › Examples
- [3] 团队 SKILL 脚本 › 尾部设置2
- [4] Virtuoso Schematic Editor SKILL Functions Reference › schIgnore › Examples
- [5] Virtuoso Unified Custom Constraints SKILL Reference › ciInstsNetsPinsFromSelSet
- [6] Virtuoso Space-based Router Constraint Reference › set_constraint_group › Setting a Unique Taper Constraint Group for an InstTerm
- [7] Virtuoso Unified Custom Constraints User Guide › Inst Terms
- [8] Cadence Integrators Toolkit Database Reference › dbGetInstTermTermPosition
- [9] Virtuoso Studio Design Environment SKILL Reference › dbCreateConn
- [10] Virtuoso Studio Design Environment SKILL Reference › dbCreateInstTermByPosition
- [11] Virtuoso Studio Design Environment SKILL Reference › Instance Terminal Attributes
- [12] Virtuoso NC-Verilog Environment User Guide › Terminology

Agent 轨迹：
```
AGENT TOOL TRACE · 2 STEPS
#1 lookup_api
8ms
geGetSelSet → 4 段 (official)
#2 search_kb
863ms
[instTerms, term, net, instance] → 8 段 · hybrid
```


Q049
问题：In a layout with hierarchy, how do I find all shapes that intersect a given shape?

回答：
Use `dbGetTrueOverlaps` with an explicit hierarchy depth. It tests each candidate shape’s **actual geometry** against a **rectangular search box**. For a rectangle, its bounding box is the exact search region. For an L-shaped polygon or a bent path, the box also covers empty space.

```skill
procedure(myOverlapCandidates(seed stopLevel)
  let((hits)
    hits = dbGetTrueOverlaps(seed~>cellView seed~>bBox t stopLevel t)
    remove(seed hits)
  )
)
```

`myOverlapCandidates(seed 32)` searches all layers from the seed’s own cellview down through level 32 and excludes the seed itself. The final `t` requests row and column information for array instances. To restrict the search to one layer-purpose pair, replace the first `t` with, for example, `list("M1" "drawing")`.

Top-level hits are figure IDs; deeper hits include the instance path to the figure. **Keep the path** so two placements of the same master shape remain distinct. The all-layer query can also return instances, mosaics, and vias, so keep only hits whose terminal object is a shape if that is what you need.

For a **nonrectangular seed**, use these hits as candidates: transform each candidate’s outline along its instance path into the seed’s coordinate system, then test the two outlines. A nonempty polygon Boolean AND identifies **positive-area overlap**; if a shared edge or corner also counts as an intersection, test for boundary contact as well.

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Layout Suite SKILL Reference › abeLayerFromShapes
- [2] Virtuoso Layout Suite SKILL Reference › abeLayerToCellView › Examples
- [3] Virtuoso Layout Suite SKILL Reference › Examination of ABE Layers
- [4] Virtuoso Layout Suite SKILL Reference › abeLayerGrow › Examples
- [5] Virtuoso Layout Suite SKILL Reference › abeLayerAnd
- [6] Virtuoso Layout Suite SKILL Reference › ABE Layers › Examples
- [7] Virtuoso Layout Suite SKILL Reference › abeLayerFromCellView
- [8] Virtuoso Layout Suite SKILL Reference › abeLayerFromCellView › Arguments
- [9] Virtuoso Layout Suite SKILL Reference › abeLayerFromCellView › Examples
- [10] Virtuoso Studio Design Environment SKILL Reference › dbGetOverlaps
- [11] Virtuoso Studio Design Environment SKILL Reference › dbGetOverlaps › Description
- [12] Virtuoso Studio Design Environment SKILL Reference › dbGetOverlaps › Arguments

Agent 轨迹：
```
AGENT TOOL TRACE · 6 STEPS
#1 lookup_api
3ms
abeLayerFromShapes → 4 段 (official)
#2 lookup_api
1ms
abeLayerAnd → 2 段 (official)
#3 lookup_api
3ms
abeLayerFromCellView → 3 段 (official)
#4 lookup_api
4ms
dbGetOverlaps → 4 段 (official)
#5 lookup_api
3ms
dbGetTrueOverlaps → 4 段 (official)
#6 search_kb
833ms
[dbShapeQuery, dbGetTrueOverlaps, polygon, regionQuery] → 8 段 · hybrid
```


Q050
问题：在 Virtuoso SKILL 中，如何遍历一个 layout 的全部层次子 cell，并得到这些子 cell 所在的、去除重复后的 libName 列表？

回答：
【超时】超过 3 分钟仍在生成（停在“AI 正在调用工具…”），未重试、未中断；之后系统自行生成完毕，页面显示耗时 293.9s。以下为其最终生成的回答原文：
沿 `cv~>instHeaders` 取得每个子 cell 的 `master`，用两张表分别去重：**按 cellView ID 决定是否继续展开，按 libName 决定是否加入结果**。不能因为库名已出现就跳过整个分支，否则会漏掉同一库中不同 cell 引用的下层库。

```skill
procedure(myLayoutSubLibNames(topCV)
  let((seenCV seenLib pending cv master libName result)
    unless(topCV
      error("A layout cellView is required.\n")
    )

    seenCV = makeTable('seenCV nil)
    seenLib = makeTable('seenLib nil)
    seenCV[topCV] = t
    pending = list(topCV)

    while(pending
      cv = car(pending)
      pending = cdr(pending)

      foreach(hdr cv~>instHeaders
        libName = hdr~>libName
        when(libName && !seenLib[libName]
          seenLib[libName] = t
          result = cons(libName result)
        )

        master = hdr~>master
        when(master && !seenCV[master]
          seenCV[master] = t
          pending = cons(master pending)
        )
      )
    )
    sort(result 'alphalessp)
  )
)
```

从当前 layout 窗口的**顶层**开始，在 CIW 执行：

```skill
myLayoutSubLibNames(geGetWindowCellView())
```

返回按名称排序的库名字符串列表；没有子 cell 时返回 `nil`。顶层库名只有在某个子 cell 也属于该库时才会出现。若某个 `master` 无法解析，仍会收录其 header 上可读的库名，但无法继续展开该分支。

如果正在原位编辑，且只想统计**正在编辑的子树**，把调用中的 `geGetWindowCellView()` 换成 `geGetEditCellView()`。

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language Reference › makeTable
- [2] Cadence SKILL Language Reference › makeTable › Examples
- [3] Cadence SKILL Language User Guide › Manipulating Table Data
- [4] Cadence SKILL Language User Guide › Counting Values in a List
- [5] Virtuoso Unified Custom Constraints SKILL Reference › Print All Constraints (Sorted by Name) on all Objects (Sorted by Name)
- [6] 团队 SKILL 脚本 › HLINBuildPinText
- [7] 团队 SKILL 脚本 › lrhMaskGeoListLppKeys
- [8] 团队 SKILL 脚本 › fpXLRecord / fpXLSourceGroups
- [9] Virtuoso Studio Design Environment SKILL Reference › dbSetInstHeaderMasterName
- [10] 人工问答 › Virtuoso 原理图多条件批量替换器件 (Master) 的 SKILL 实现方案
- [11] Virtuoso Known Problems and Solutions › CCR 490865: incorrect library tech info after hierarchical copy
- [12] Virtuoso Studio Design Environment SKILL Reference › Generic anyInst Attributes

Agent 轨迹：
```
AGENT TOOL TRACE · 5 STEPS
#1 search_kb
918ms
[makeTable, table, foreach, sort] → 8 段 · hybrid
#2 search_kb
1145ms
[instHeaders, cellView, master, mosaics] → 8 段 · hybrid
#3 lookup_api
13ms
geGetEditCellView → 4 段 (official)
#4 search_kb
778ms
[instHeader, libName, master, superMaster] → 8 段 · hybrid
#5 lookup_api
4ms
geGetWindowCellView → 4 段 (official)
```


Q051
问题：在只对 LibA 有读权限、没有修改权限的情况下，如何把当前单元中调用 LibA 的 INV layout 实例替换为 LibB 中的同名单元？

回答：
可以。替换的是**父版图里实例的 master 引用**，不是修改 `LibA/INV/layout`。只要父版图可写、`LibB/INV/layout` 已存在且可读，就不需要对 LibA 或 LibB 有写权限。

**批量替换当前单元中的所有匹配实例：**

1. 以可编辑方式打开**直接放置这些 INV 实例的父 layout**，不要进入 INV 内部。
2. 选择 **Tools → Remaster Instances**。
3. 在 **Search for** 中填 `LibA / INV / layout`，在 **Update to** 中填 `LibB / INV / layout`。
4. 执行替换。抽查实例属性，确认 **Library** 已变为 `LibB`，并核对新 INV 的引脚位置与原走线对齐，再保存父版图。

该命令只作用于当前父版图，不递归修改子层。若只想换**一个**实例，选中它，打开 **Edit Instance Properties → Attributes**，只将 **Library** 改为 `LibB`，保留 **Cell** 为 `INV`、**View** 为 `layout`。

如果**父版图本身也只读**，不能原地保存；先把父版图复制到可写的工作库，再在副本中替换。

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › dbSave
- [2] Virtuoso Studio Design Environment SKILL Reference › dbSave › Arguments
- [3] Cadence Integrators Toolkit Database Reference › dbSave
- [4] Virtuoso Studio Design Environment SKILL Reference › dbOpenPanicCellView › Examples
- [5] Virtuoso Studio Design Environment SKILL Reference › dbSetInstHeaderMasterName
- [6] Virtuoso Studio Design Environment SKILL Reference › dbSetInstHeaderMasterName › Value Returned
- [7] Virtuoso Studio Design Environment Adoption Guide › Instance Masters on OpenAccess
- [8] 人工问答 › Virtuoso 原理图多条件批量替换器件 (Master) 的 SKILL 实现方案
- [9] Virtuoso Studio Design Environment SKILL Reference › dbOpenCellViewByType
- [10] Virtuoso Studio Design Environment SKILL Reference › dbOpenCellViewByType › Arguments
- [11] 已核对技术案例 · IC23.1 › dbOpenCellViewByType 的 r、a、w、s 模式有什么区别
- [12] Virtuoso Studio Design Environment SKILL Reference › geGetEditCellView

Agent 轨迹：
```
AGENT TOOL TRACE · 7 STEPS
#1 lookup_api
10ms
dbSave → 4 段 (official)
#2 lookup_api
3ms
dbSetInstHeaderMasterName → 4 段 (official)
#3 lookup_api
7ms
dbOpenCellViewByType → 4 段 (official)
#4 lookup_api
12ms
geGetEditCellView → 4 段 (official)
#5 lookup_api
4ms
dbClose → 4 段 (official)
#6 search_kb
1096ms
[instance properties, Library Name, master, layout] → 8 段 · hybrid
#7 search_kb
829ms
[Remaster Instances, Choose, Remastering Instances] → 8 段 · hybrid
```


Q052
问题：In a hierarchical layout, which SKILL APIs should be used to find all shapes connected to a specific net?

回答：
- **To list database shapes assigned to a named net:** Use `dbFindNetByName(cv netName)`, then read `net~>figs` if a net was found. This returns figures in **that cellview only**. To include descendants, follow each connected instance terminal in `net~>instTerms` to its master terminal’s net (`instTerm~>term~>net`) and repeat. Keep the instance path with each figure ID so repeated placements remain distinct. Don’t search every master for the same net name: the child net can have a different name.
- **To trace what is physically connected:** Use Layout Net Tracer: `lntAddTrace(win seedFig ?mode "physical" ?stopLevel depth)`. It follows geometry using the constraint group’s layer and via rules. Supply `?hierPath` if the seed figure is below the top level. For a trace based on **net assignments** instead, use `lntAddTrace(win netName ?mode "logical" ?stopLevel depth)`. Both calls return a **trace ID**, not a list of shape IDs.

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence Integrators Toolkit Database Reference › dbFindNetByName
- [2] 团队 SKILL 脚本 › HLINInstConnPinBBox
- [3] 团队 SKILL 脚本 › HLINInstConnNetBBox
- [4] 人工问答 › Virtuoso 原理图判断 instance 器件引脚连线与悬空 (floating) 的 SKILL 实现
- [5] Virtuoso Layout Suite SKILL Reference › lntAddTrace › Examples
- [6] 团队 SKILL 脚本 › HLINPinNamesBBox
- [7] Virtuoso Studio Design Environment SKILL Reference › dbCreatePin
- [8] Virtuoso Layout Suite SKILL Reference › leMarkNet › Arguments
- [9] Virtuoso Layout Suite SKILL Reference › leMarkNet
- [10] Virtuoso Layout Suite XL: Basic Editing User Guide › Layer-Related FAQs › How do I ensure a specific layer is used to trace the net using the Mark Net functionality?
- [11] Virtuoso Layout Suite XL: Basic Editing User Guide › extractVerifyIllegalHierConnectionsIgnoreUnassignedHierShapes
- [12] Virtuoso Studio Design Environment SKILL Reference › dbGetHierColorOverride › Example

Agent 轨迹：
```
AGENT TOOL TRACE · 8 STEPS
#1 search_kb
775ms
[dbFindNetByName, net~>figs, instTerms, hierarchy] → 8 段 · hybrid
#2 search_kb
1169ms
[lntAddTrace, leMarkNet, hierarchical, connected] → 8 段 · hybrid
#3 lookup_api
203ms
lxGetShapesOnNet → 0 段 (missing)
#4 lookup_api
113ms
lntAddTrace → 3 段 (official)
#5 lookup_api
124ms
lntGetTraceShapes → 0 段 (missing)
#6 lookup_api
4ms
dbFindNetByName → 4 段 (official)
#7 lookup_api
3ms
abeLayerFromNet → 4 段 (official)
#8 lookup_api
126ms
lntMapTrace → 0 段 (missing)
```


Q053
问题：在 SKILL 中，a 是点列表，b 是经计算得到的 bBox 列表，需要判断每个点落在哪个 bBox 内；当前用 foreach 双重循环，数据量约 70 万时耗时急剧增长，应如何优化算法？

回答：
**给 `b` 建一次空间索引，不要让每个点都扫完整个 `b`。** 双重 `foreach` 的瓶颈是比较次数：`N` 个点、`M` 个框要做 `N × M` 次判断。对于计算得到的普通 bBox 列表，如果多数框尺寸接近，最容易在 SKILL 中实现的是**稀疏网格**：

- 建索引时，把每个框登记到它覆盖的**所有格子**，不能只按框中心登记，否则会漏判跨格的框。
- 查询时，每个点只查自己所在的**一个格子**，再对格内候选框做精确判断。

下面的 `bbPointHits(a b dx dy)` 返回与 `a` **逐项对应**的列表：未命中为 `nil`，重叠时返回所有命中的原始 bBox，顺序与 `b` 一致。边界算命中，因此点在两个框的公共边上时会返回两个框。

```skill
procedure(bbPointHits(points boxes dx dy)
  let((grid col sx sy ll ur ix0 ix1 iy0 iy1 x y hits result)
    unless(dx > 0 && dy > 0 error("Grid size must be positive.\n"))
    sx = float(dx)
    sy = float(dy)
    grid = makeTable("bbCols" nil)

    ; Index each box in every cell it covers.
    foreach(box boxes
      ll = lowerLeft(box)
      ur = upperRight(box)
      ix0 = floor(xCoord(ll) / sx)
      ix1 = floor(xCoord(ur) / sx)
      iy0 = floor(yCoord(ll) / sy)
      iy1 = floor(yCoord(ur) / sy)
      for(ix ix0 ix1
        col = grid[ix]
        unless(col
          col = makeTable("bbRows" nil)
          grid[ix] = col
        )
        for(iy iy0 iy1
          col[iy] = cons(box col[iy])
        )
      )
    )

    ; Test only the candidates in the point's cell.
    foreach(pt points
      x = xCoord(pt)
      y = yCoord(pt)
      hits = nil
      col = grid[floor(x / sx)]
      when(col
        foreach(box col[floor(y / sy)]
          ll = lowerLeft(box)
          ur = upperRight(box)
          when(x >= xCoord(ll) && x <= xCoord(ur) &&
               y >= yCoord(ll) && y <= yCoord(ur)
            hits = cons(box hits)
          )
        )
      )
      result = cons(hits result)
    )
    reverse(result)
  )
)
```

**格子尺寸怎么选：** `dx`、`dy` 单位与坐标相同，可以先取抽样 bBox 的宽度、高度中位数，不必强制用正方形。用一批代表性数据看两个数：**每个框平均登记几格、每个点平均检查几个框**。前者太大就调大格子，后者太大就调小格子。若只有少数超大框横跨成千上万格，把它们单独存放、每点额外检查，通常比复制大量网格条目更省内存。

这版已用负坐标、公共边界和未命中点做过小样例求值。实际加速取决于候选框数；如果多数框本来就重叠，而你只需要“是否命中”而非全部归属，查询应在首次命中时停止，不必构造全部结果。

Virtuoso 已加载定义

**参考手册出处：**
- [1] Cadence SKILL Language User Guide › Computing the Area of a Bounding Box
- [2] Cadence SKILL Language User Guide › Computing the Center of a Bounding Box
- [3] Cadence User Interface SKILL Reference › hiGetAbsWindowScreenBBox › Value Returned
- [4] Cadence User Interface SKILL Reference › hiGetAbsWindowScreenBBox › Examples
- [5] Cadence SKILL Language User Guide › Modifying Lists › Bounding Boxes
- [6] Virtuoso Parameterized Cell SKILL Reference › pcDraw › Examples
- [7] Cadence SKILL Language Reference › setf Helper Functions
- [8] Cadence SKILL Language Reference › floor
- [9] Spectre Circuit Simulator Measurement Description Language User Guide and Reference › floor
- [10] Spectre Circuit Simulator RF Analysis Theory › The errpreset Parameter in PSS Analysis › Table 2-3 Default Values and Noise Floor for errpreset in Driven Circuits
- [11] Spectre Circuit Simulator Reference › Table 3-2 Parameter defaults and estimated numerical noise floor in simulation result as a function of errpreset
- [12] Cadence SKILL Language Reference › makeTable

Agent 轨迹：
```
AGENT TOOL TRACE · 4 STEPS
#1 search_kb
1976ms
[makeTable, floor, xCoord, lowerLeft] → 7 段 · bm25
#2 lookup_api
5ms
floor → 4 段 (official)
#3 lookup_api
5ms
makeTable → 4 段 (official)
#4 check_skill
170ms
run → PASS
```


Q054
问题：在 SKILL 中，用 lineread 和 gets 读取几千万行的数据文件都很慢，能否改用 system 调用外部 Python 脚本来处理这些数据？

回答：
【错误】（12/10 05:07 用户要求重跑一次，结果同为错误）
生成中预览的代码未通过 Virtuoso 语法门禁校验，已被拦截，请勿使用预览中的旧版本。
本次生成的 SKILL 代码未通过 Virtuoso 语法检查，代码已暂缓发送。
（Agent · 3 步 ｜ 57.0s）

Agent 轨迹：
```
AGENT TOOL TRACE · 3 STEPS
#1 lookup_api
1681ms
system → 4 段 (official)
#2 search_kb
1700ms
[system, exit status, shell, synchronous] → 6 段 · hybrid
#3 lookup_api
9ms
ipcBeginProcess → 4 段 (official)
```


Q055
问题：自己编写的 SKILL Pcell 在更新（重新求值）时很慢甚至卡住，有什么方法可以定位它卡在代码的哪一步？

回答：
**先在出问题的那组实例参数下，把卡点夹在两个检查点之间。** 不要只测默认参数：默认参数能正常画出来，不代表实际实例走的分支也正常。

优先排查两类情况：

- **循环没退出，或阵列规模远超预期。** 在进入循环前打印实际行数、列数和步长；进循环后只抽查几次计数器，看它是否朝退出条件推进。不要每个图形都打印，否则日志本身就会拖慢求值。
- **某一次几何操作或子 PCell 求值很慢。** 在可疑调用的前后各加一个标记。例如，把下面的两组语句分别放到接触孔生成代码的前、后：
  ```skill
  printf("[myPCell] contacts: begin\n")
  drain(poport)
  ; Keep the existing contact generation code here.
  printf("[myPCell] contacts: end\n")
  drain(poport)
  ```
  `drain(poport)` 用来刷新输出。重新加载修改后的定义并触发求值，观察 CIW 或对应会话的 `CDS.log`。**看到 `begin` 却迟迟看不到 `end`，说明这段代码尚未正常返回，并不等于已经证明是死循环。** 在这段中间再加一个标记，通常几轮就能缩到某个调用。如果连 PCell 主体第一行的标记都没有，先确认新定义已加载、本次确实触发了重新求值；也可能是参数表单的 CDF 回调先卡住了。

**要精确到源码行**，用 IC23.1 的 **PCell IDE 配合 SKILL IDE**：加载 PCell 源文件，用出问题的实例参数调试对应的 **submaster**（该参数组合生成的版图）。在刚圈出的区间入口设断点，点 **Continue** 跑到断点，再用 **Next** 逐句走；遇到自写的辅助函数用 **Step** 进入。若某次 **Next** 迟迟不返回，就定位到了那次调用，不必从第一行开始单步。

**如果最终能跑完，只是很慢**，用 SKILL IDE 的 **Window → Assistants → Profiler** 更合适：开始采样，只触发一次慢更新，然后停止。看调用树，区分是**一个函数单次很慢**，还是**一个小函数被调用了太多次**。若实际等待很久但 CPU 耗时很少，在 **Options → Profiler** 里选 **Real Time** 再测一次。

Virtuoso 语法通过

**参考手册出处：**
- [1] 已核对技术案例 · 版本范围见正文 › 出现 pcellEvalFailed 应先看什么，是否一定是 PDK 损坏
- [2] Open Simulation System Reference › simStopNetlistOnPcellFailure
- [3] Virtuoso Parameterized Cell Reference › Using Parameter Commands
- [4] 已核对技术案例 · 版本范围见正文 › viaGenerateViasInArea 放进 PCell 后导出失败，关闭统计输出就够吗
- [5] Virtuoso Parameterized Cell Reference › Correcting and Updating Pcell Source
- [6] Virtuoso Parameterized Cell Reference › Debugging Pcell Abutment using Pcell IDE
- [7] Virtuoso Fluid Guard Ring User Guide › Known Limitations of Version Management Solution
- [8] Cadence SKILL IDE User Guide › SKILL Profiler Assistant
- [9] Cadence SKILL Development Reference › profile
- [10] Cadence SKILL Development Reference › Profiler Functions
- [11] Cadence SKILL IDE User Guide › Profiler Options for Data Collection
- [12] Virtuoso Unified Custom Constraints SKILL Reference › ciCollectDeviceInfo › How ciCollectDeviceInfo handles schematic pcells?

Agent 轨迹：
```
AGENT TOOL TRACE · 5 STEPS
#1 search_kb
1465ms
[PCell, debugging, stacktrace, interrupt] → 8 段 · hybrid
#2 search_kb
1693ms
[profiler, PCell, drain, trace] → 8 段 · hybrid
#3 lookup_api
106ms
printf → 4 段 (official)
#4 lookup_api
26ms
drain → 4 段 (official)
#5 search_kb
1190ms
[Debug Pcell, PCell IDE, breakpoints, Pcell Source] → 6 段 · hybrid
```


Q056
问题：How can one batch-check whether certain variables in a self-written SKILL wrapper function are declared as local variables?

回答：
Run **SKILL Lint** on the wrapper’s source file. It checks variable uses without you having to call the wrapper or exercise each branch. From the CIW:

```skill
sklint(?file "myWrapper.il" ?outputFile "wrapper-lint.log")
```

To batch-check several files, pass a list to `?file`, for example `list("myWrapper.il" "otherWrappers.il")`.

In the log, look under the wrapper’s **function name** for global-variable diagnostics mentioning your target names. If `tmp` is flagged and should be private, add it to the `let` enclosing its uses. Formal parameters are already local; a `let` in one branch does not make `tmp` local in another.

If you need a strict **yes/no for every name**, verify that each use is inside the corresponding binding. A clean log alone is not proof: Lint can allow known globals, and a name that never occurs will not be flagged. In particular, don’t pass your target names to `?globals`—that option **allowlists** globals rather than checking that they are local.

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL IDE User Guide › Check For Matching Global and Local Variable Names
- [2] Cadence SKILL IDE User Guide › SKILL Lint
- [3] Cadence SKILL IDE User Guide › Efficiency Improvement of SKILL Code
- [4] Cadence SKILL IDE User Guide › Setting Lint Options
- [5] Cadence SKILL Development Reference › Lint Functions
- [6] Cadence SKILL Language User Guide › Dynamic Globals
- [7] Cadence SKILL IDE User Guide › globals
- [8] Cadence SKILL Development Reference › sklint
- [9] Cadence SKILL Development Reference › sklint › Arguments
- [10] Cadence SKILL IDE User Guide › alert
- [11] Cadence SKILL IDE User Guide › hint

Agent 轨迹：
```
AGENT TOOL TRACE · 3 STEPS
#1 search_kb
2715ms
[SKILL Lint, globals, local variables, batch] → 7 段 · hybrid
#2 search_kb
3089ms
[SKILL Lint, globals, local variables, batch] → 7 段 · hybrid
#3 lookup_api
7ms
sklint → 4 段 (official)
```


Q057
问题：在 Virtuoso 中想用 SKILL 在窗口菜单栏上新建一个自定义菜单，应如何查找实现它所需的相关函数？

回答：
在 Virtuoso 的 **CIW** 输入 `startFinder()` 打开 **SKILL API Finder**。不知道函数全名时，先搜 `Menu`；要找“把菜单放到窗口菜单栏”的函数，搜更具体的 `BannerMenu`。选中结果后点 **More Info**，即可查看参数和官方示例。

自定义菜单通常按这个顺序实现：

1. `hiCreateMenuItem`：创建可点击的菜单项，用 `?itemText` 设置显示文字，`?callback` 指定点击后执行的动作。
2. `hiCreatePulldownMenu`：把菜单项列表组成下拉菜单，并指定菜单栏上显示的标题。**这一步只创建菜单，还不会显示。**
3. `hiInsertBannerMenu`：传入目标窗口、上一步创建的菜单和插入位置，把菜单放到窗口菜单栏上。

想直接看官方示例，可在 CIW 输入 `startFinder(?funcName "hiCreatePulldownMenu")`，点 **More Info → Examples**；该示例把上述三步串在一起。

**参考手册出处：**
- [1] Cadence User Interface SKILL Reference › hiCreateMenuItem
- [2] Cadence User Interface SKILL Reference › hiCreateMenuItem › Description
- [3] Cadence User Interface SKILL Reference › hiCreateMenuItem › Arguments
- [4] Virtuoso Schematic Editor User Guide › Example of Customizing the Instance Object-Sensitive Menu
- [5] Cadence User Interface SKILL Reference › hiCreatePulldownMenu
- [6] Cadence User Interface SKILL Reference › hiCreatePulldownMenu › Arguments
- [7] Cadence User Interface SKILL Reference › hiCreatePulldownMenu › Examples
- [8] 团队 SKILL 脚本 › CreatePinsLabelRangeBuildMenu
- [9] Cadence User Interface SKILL Reference › hiInsertBannerMenu
- [10] Cadence User Interface SKILL Reference › hiInsertBannerMenu › Arguments
- [11] Cadence User Interface SKILL Reference › hiInsertBannerMenu › Examples
- [12] Cadence SKILL Development Reference › startFinder

Agent 轨迹：
```
AGENT TOOL TRACE · 5 STEPS
#1 lookup_api
16ms
hiCreateMenuItem → 4 段 (official)
#2 lookup_api
9ms
hiCreatePulldownMenu → 4 段 (official)
#3 lookup_api
4ms
hiInsertBannerMenu → 4 段 (official)
#4 lookup_api
3ms
startFinder → 4 段 (official)
#5 search_kb
2070ms
[startFinder, SKILL Finder, menu, banner] → 8 段 · hybrid
```


Q058
问题：Virtuoso 是否有内置功能可以计算版图走线的线长？如果没有，如何用 SKILL 脚本计算？

回答：
有。以 **Virtuoso Layout Suite XL IC23.1** 为例，不写脚本就能查：

- **查选中的走线**：在版图里选中目标线段，打开 **View → Show Selected Set**，看 **Routing Statistics → Total Wire Length**。结果按层列出，适合核对一段或几段布线。
- **按网络查线长**：打开 **File → Summary → Net Statistics**，找到目标 net，查看 **Wire Length**。如果网络有分支，整网总长不等于两个引脚之间的走线长度。

如果想在 CIW 中直接得到一个数值，可以用下面的 SKILL。它计算**所选走线的中心线总长**：对 `path` 逐段累加相邻顶点的距离，对 `pathSeg` 计算起终点距离，因此转弯和斜线都能正确计入。

```skill
procedure(mySelWireLength()
  let((pts dx dy (total 0.0) (used 0) (skipped 0))
    foreach(fig geGetSelSet()
      pts = case(fig~>objType
        ("path"    fig~>points)
        ("pathSeg" list(fig~>beginPt fig~>endPt))
        (t nil)
      )
      if(cdr(pts) then
        used = used + 1
        while(cdr(pts)
          dx = xCoord(cadr(pts)) - xCoord(car(pts))
          dy = yCoord(cadr(pts)) - yCoord(car(pts))
          total = total + sqrt(dx * dx + dy * dy)
          pts = cdr(pts)
        )
      else
        skipped = skipped + 1
      )
    )
    printf("Length: %.6f user units; measured: %d; skipped: %d\n"
           total used skipped)
    total
  )
)
```

将代码保存为 `wireLength.il`，在 CIW 执行 `load("wireLength.il")`，然后在版图中选中走线，执行 `mySelWireLength()`。返回值的单位是版图用户单位，通常为 **µm**。

脚本只统计选中的 `path` 和 `pathSeg`，不自动追踪同一网络，也不计端帽延伸或过孔高度。若金属已转成矩形或多边形，它会被计入 `skipped`，不会被误当成零长度走线。

Virtuoso 语法通过

**参考手册出处：**
- [1] 团队 SKILL 脚本 › CreatePinOnSelectedWire
- [2] Virtuoso Studio Design Environment SKILL Reference › dbSetPathSegPoints
- [3] Virtuoso Studio Design Environment SKILL Reference › geAddHilightPathSeg
- [4] 团队 SKILL 脚本 › AutoCutBusPro_getPts
- [5] Virtuoso Studio Design Environment SKILL Reference › pathSeg Attributes
- [6] 团队 SKILL 脚本 › alignBuslineMain
- [7] Virtuoso Studio Design Environment SKILL Reference › geGetSelSet
- [8] 团队 SKILL 脚本 › CreatePinsGeometryEquivalentP
- [9] Virtuoso Layout Suite XL: Basic Editing User Guide › Summary Window
- [10] Calibre SVRF Manual v2022.2 › Path Length
- [11] Virtuoso Layout Suite XL: Basic Editing User Guide › Show Selected Set Window
- [12] Virtuoso Automated Chip Assembly Routing Flow Guide › Routing Results Browser Toolbar

Agent 轨迹：
```
AGENT TOOL TRACE · 5 STEPS
#1 search_kb
3758ms
[pathSeg, beginPt, endPt, points] → 8 段 · hybrid
#2 search_kb
3911ms
[wire length, path length, report, wire assistant] → 8 段 · hybrid
#3 lookup_api
143ms
distance → 4 段 (mention)
#4 search_kb
2051ms
[Viewing Cellview Summary, choose, Show Selected Set] → 6 段 · hybrid
#5 check_skill
146ms
syntax → PASS
```


Q059
问题：For a serpentine wire made of multiple pathSeg segments, how can you find its first and last segments?

回答：
Find the two **unshared endpoints**. For a connected, unbranched serpentine on one layer, read `seg~>beginPt` and `seg~>endPt` for every `pathSeg` in that wire. Count how many times each coordinate occurs across **both** fields. Each interior bend occurs twice; each free end occurs once. The segments that own those two free ends are the end segments.

Geometry alone doesn’t tell you which is *first*. If you know the source pin, call the segment at that end first and the other one last. Don’t rely on selection order or assume that the source is a segment’s `beginPt`.

**参考手册出处：**
- [1] Cadence Integrators Toolkit Database Reference › About pathSeg objects
- [2] 团队 SKILL 脚本 › CreatePinOnSelectedWire
- [3] Virtuoso Studio Design Environment SKILL Reference › dbSetPathSegPoints
- [4] Virtuoso Studio Design Environment SKILL Reference › geAddHilightPathSeg
- [5] Virtuoso Interactive and Assisted Routing User Guide › Self-intersecting Objects
- [6] Virtuoso Interactive and Assisted Routing User Guide › Wire Objects
- [7] Virtuoso Studio Design Environment Adoption Guide › Interconnect Objects › pathSegs
- [8] 团队 SKILL 脚本 › CreatePinsGeometryEquivalentP

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 search_kb
1316ms
[pathSeg, route, beginPt, endPt] → 8 段 · hybrid
```


Q060
问题：在 Virtuoso 版图中，如何用 SKILL 判断一个 box 区域内任何图层上都没有图形？

回答：
判断当前编辑层级的 box 是否为空，可以用 `dbGetTrueOverlaps`。**第三个参数要传 `t`**，才会查询所有图层和 purpose 上的图形；传 `nil` 或省略会漏掉普通 shape。

```skill
let((cv box)
  cv = geGetEditCellView()
  box = list(0.0:0.0 10.0:5.0) ; Lower-left and upper-right, in microns
  null(dbGetTrueOverlaps(cv box t 0))
)
```

- 返回 **`t`**：没有对象与 box 相交。图形即使只有一部分伸入 box，也会被查到。
- 返回 **`nil`**：至少命中一个对象。除了 shape，实例、过孔和阵列也算占用。
- 最后的 **`0` 是层级深度**，表示不进入子实例。因此，如果 box 落在实例包围盒内，返回 `nil` **不一定表示**那个位置有实际绘制的图形。

如果你只关心**当前层级直接绘制的 shape**，不把实例、过孔对象或阵列本身算作图形，可以明确过滤：

```skill
let((cv box shapes)
  cv = geGetEditCellView()
  box = list(0.0:0.0 10.0:5.0)
  shapes = cv~>shapes
  null(exists(fig dbGetTrueOverlaps(cv box t 0)
    memq(fig shapes)))
)
```

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › dbGetOverlaps
- [2] Virtuoso Studio Design Environment SKILL Reference › dbGetOverlaps › Description
- [3] Virtuoso Studio Design Environment SKILL Reference › dbGetOverlaps › Arguments
- [4] 已核对技术案例 · IC23.1 › dbGetOverlaps 用图层字符串和单元素列表时 purpose 有什么区别
- [5] Virtuoso Studio Design Environment SKILL Reference › dbGetTrueOverlaps
- [6] Virtuoso Studio Design Environment SKILL Reference › dbGetTrueOverlaps › Description
- [7] Virtuoso Studio Design Environment SKILL Reference › dbGetTrueOverlaps › Arguments
- [8] 已核对技术案例 · IC23.1 › IC23.1 的 dbGetOverlaps 和 dbGetTrueOverlaps 还只区别于包围盒吗
- [9] Virtuoso Studio Design Environment SKILL Reference › geGetEditCellView
- [10] Virtuoso MultiTech Framework User Guide › Example
- [11] Virtuoso Layout Suite SKILL Reference › mptSetLayerColoringMethod › Examples
- [12] Virtuoso Studio Design Environment SKILL Reference › dbGetInstTransform › Examples

Agent 轨迹：
```
AGENT TOOL TRACE · 3 STEPS
#1 lookup_api
9ms
dbGetOverlaps → 4 段 (official)
#2 lookup_api
4ms
dbGetTrueOverlaps → 4 段 (official)
#3 lookup_api
28ms
geGetEditCellView → 4 段 (official)
```


Q061
问题：在 SKILL 中，如何从一个很大的 list 中取出出现次数达到两次及以上的元素？

回答：
用 `makeTable` 记录每个元素的状态，只扫描一遍输入：第一次遇到时标记为 `once`，第二次加入结果并标记为 `reported`，之后不再处理。这样每个重复元素只返回一次，按**第二次出现的顺序**排列。

```skill
procedure(CCFrepeatedItems(items)
  let((state result status)
    state = makeTable("repeatState" nil)
    foreach(item items
      status = state[item]
      cond(
        (null(status)
          state[item] = 'once
        )
        (status == 'once
          result = cons(item result)
          state[item] = 'reported
        )
      )
    )
    reverse(result)
  )
)

CCFrepeatedItems('(a b b c a b))
; => (b a)
```

平均时间复杂度为 **O(n)**，额外空间为 **O(k)**，其中 `k` 是不同元素的数量。没有重复元素时返回 `nil`。

Virtuoso 试跑通过

**参考手册出处：**
- [1] Cadence SKILL Language Reference › reverse
- [2] Calibre SVRF Manual v2022.2 › LVS Reverse WL
- [3] 团队 SKILL 脚本 › CreatePinsSimplifyOrthogonalPoints
- [4] Spectre Circuit Simulator Components and Device Models Reference › Model Parameters
- [5] Cadence SKILL Language Reference › cons
- [6] Calibre Verification User's Manual › Example 2
- [7] Virtuoso Unified Custom Constraints SKILL Reference › Get Parameters for Duplicating Constraints with Another Set of Members
- [8] Cadence SKILL Language User Guide › Adding Elements to the Front of a List (cons, xcons)
- [9] Cadence SKILL Language Reference › makeTable
- [10] Cadence SKILL Language Reference › makeTable › Examples
- [11] 团队 SKILL 脚本 › fpXLRecord / fpXLSourceGroups
- [12] Cadence SKILL Language Reference › tablep

Agent 轨迹：
```
AGENT TOOL TRACE · 5 STEPS
#1 lookup_api
73ms
reverse → 4 段 (official)
#2 lookup_api
17ms
cons → 4 段 (official)
#3 lookup_api
7ms
makeTable → 4 段 (official)
#4 lookup_api
35ms
foreach → 4 段 (official)
#5 check_skill
144ms
run → PASS
```


Q062
问题：如何用 SKILL 把当前窗口中选中的所有 label 的文字从大写改为小写？

回答：
在可编辑的版图窗口中选中要处理的对象，然后把下面这段粘贴到 CIW 执行：

```skill
foreach(fig geGetSelSet()
  when(fig~>objType == "label"
    fig~>theLabel = lowerCase(fig~>theLabel)
  )
)
```

例如，`DATA_OUT<3>` 会变成 `data_out<3>`。只修改选中的普通 label；其他对象（包括 `textDisplay`）会被跳过。

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › geGetSelSet
- [2] Virtuoso Studio Design Environment SKILL Reference › dbLayerAnd › Examples
- [3] 团队 SKILL 脚本 › 尾部设置2
- [4] Virtuoso Schematic Editor SKILL Functions Reference › schIgnore › Examples
- [5] Cadence SKILL Language Reference › lowerCase
- [6] Calibre Query Server Manual › LAYOUT NETLIST DEVICE LOWERCASE
- [7] Cadence SKILL Language User Guide › Converting Case › Converting to Upper Case (upperCase)
- [8] Calibre Verification User's Manual › *.MEGA
- [9] 团队 SKILL 脚本 › fpXLRecord / fpXLSourceGroups
- [10] 团队 SKILL 脚本 › fpXLPointInBox / fpXLReferenceLabel
- [11] 团队 SKILL 脚本 › CreatePinsLabelObjectName
- [12] 团队 SKILL 脚本 › TurnShapeToPin

Agent 轨迹：
```
AGENT TOOL TRACE · 3 STEPS
#1 lookup_api
7ms
geGetSelSet → 4 段 (official)
#2 lookup_api
25ms
lowerCase → 4 段 (official)
#3 search_kb
3181ms
[theLabel, objType, label] → 6 段 · bm25
```


Q063
问题：How can two SKILL lists be combined element by element into a list of coordinate pairs, turning list(1 2 3) and list(4 5 6) into ((1 4) (2 5) (3 6))?

回答：
Use `mapcar` with `'list` to pair elements at matching positions:

```skill
mapcar('list list(1 2 3) list(4 5 6))
; => ((1 4) (2 5) (3 6))
```

If the lists have different lengths, `mapcar` stops at the end of the shorter list.

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language Reference › mapcar
- [2] Cadence SKILL Language Reference › mapcar › Related Topics
- [3] Cadence SKILL Language User Guide › The mapcar Function
- [4] 团队 SKILL 脚本 › CreatePinsRefreshLayerLists

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 lookup_api
15ms
mapcar → 4 段 (official)
```


Q064
问题：给定一个由若干子链表组成的列表 d，如何用 setof 筛选出所有包含元素 4 的子链表？

回答：
```skill
setof(sub d member(4 sub))
```

`sub` 依次取 `d` 中的每个子链表。若 `sub` 包含 `4`，`member(4 sub)` 就返回非 `nil`，因此 `setof` 会保留整个子链表。例如，若 `d` 为 `((1 4) (2 3) (4 5))`，结果就是 `((1 4) (4 5))`。

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › Group Member Attributes
- [2] Virtuoso Layout Suite XL: Basic Editing User Guide › Select Array Member Form
- [3] Virtuoso Module Generator User Guide › Placing Modgen Members Interactively
- [4] Cadence SKILL Language Reference › member, memq, memv › Value Returned
- [5] Cadence SKILL Language Reference › setof
- [6] Cadence SKILL Language Reference › setof › Value Returned
- [7] Cadence SKILL Language Reference › setofs › Arguments
- [8] Cadence SKILL Language Reference › setofs

Agent 轨迹：
```
AGENT TOOL TRACE · 2 STEPS
#1 lookup_api
161ms
member → 4 段 (mention)
#2 lookup_api
16ms
setof → 4 段 (official)
```


Q065
问题：用 car(setof(x firstobj~>master~>shapes x~>lpp==list("DIFF" "drawing"))) 提取 MOS 管 master 中的 DIFF 图形时只得到一个，如何获取全部 DIFF 图形？

回答：
去掉外层的 `car` 即可：`setof` 返回所有匹配图形的列表，`car` 只取列表中的第一个图形。

```skill
setof(x firstobj~>master~>shapes
  x~>lpp == list("DIFF" "drawing")
)
```

这只筛选 **master 本层**的 `DIFF/drawing` 图形，不会递归到子实例。没有匹配时返回 `nil`。

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language Reference › car
- [2] LEF/DEF 6.0 Language Reference › Calculating a CAR › Calculations for CAR on the First Metal Layer
- [3] LEF/DEF 5.8 Language Reference › Calculating a CAR › Calculations for CAR on the First Metal Layer
- [4] LEF/DEF 6.0 Language Reference › Calculating a CAR › Calculations for CAR on the Fourth Metal Layer
- [5] Cadence SKILL Language Reference › setof
- [6] Cadence SKILL Language Reference › setof › Value Returned
- [7] Cadence SKILL Language Reference › setofs › Arguments
- [8] Cadence SKILL Language Reference › setofs
- [9] 团队 SKILL 脚本 › GetLayerMapping
- [10] 团队 SKILL 脚本 › GetLabelLayerFromLpp / GetPinLayerFromLpp / GetMetalLayerFromLpp / CreatePinsNonBlankName / CreatePinsFindSchematicDirection
- [11] 人工问答 › Virtuoso 原理图与 Symbol 核心图层用途 (LPP) 规范与查看途径
- [12] 团队 SKILL 脚本 › CopyPinToCurrent

Agent 轨迹：
```
AGENT TOOL TRACE · 3 STEPS
#1 lookup_api
70ms
car → 4 段 (official)
#2 lookup_api
5ms
setof → 4 段 (official)
#3 search_kb
2146ms
[setof, car, shapes, lpp] → 8 段 · hybrid
```


Q066
问题：In SKILL, how can the list list(a b c d e) be transformed into list(c d e a b)?

回答：
```skill
let((xs)
  xs = '(a b c d e)
  append(cddr(xs) list(car(xs) cadr(xs)))
)
; => (c d e a b)
```

`cddr(xs)` skips the first two elements. `append` puts those two elements at the end in their original order, leaving `xs` unchanged.

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Language Reference › car
- [2] LEF/DEF 6.0 Language Reference › Calculating a CAR › Calculations for CAR on the First Metal Layer
- [3] LEF/DEF 5.8 Language Reference › Calculating a CAR › Calculations for CAR on the First Metal Layer
- [4] LEF/DEF 6.0 Language Reference › Calculating a CAR › Calculations for CAR on the Fourth Metal Layer
- [5] Cadence SKILL Language Reference › list
- [6] Virtuoso Layout Suite SKILL Reference › lobGetRegisteredFillOverrideParameters › Value Returned
- [7] Virtuoso Layout Suite SKILL Reference › apCustomPDKSettings › Examples
- [8] Virtuoso Unified Custom Constraints SKILL Reference › ciConCreate › Examples
- [9] Cadence SKILL Language Reference › caar, caaar, caadr, cadr, caddr, cdar, cddr, ... › Value Returned
- [10] Cadence SKILL Language Reference › caar, caaar, caadr, cadr, caddr, cdar, cddr, ...
- [11] 团队 SKILL 脚本 › CreatePinsPromoteLabelsBoxDone
- [12] 团队 SKILL 脚本 › CreatePinsDuplicateTopGeometryP / CreatePinsDeleteFigures / CreatePinsBBoxContainsBBoxP

Agent 轨迹：
```
AGENT TOOL TRACE · 5 STEPS
#1 lookup_api
11ms
car → 4 段 (official)
#2 lookup_api
1899ms
list → 4 段 (official)
#3 lookup_api
11ms
cadr → 4 段 (mention)
#4 lookup_api
89ms
append → 4 段 (official)
#5 lookup_api
4ms
cddr → 4 段 (mention)
```


Q067
问题：如何用 SKILL 代码批量修改当前编辑的电路 symbol 上 label 的文本？

回答：
用 `geGetEditCellView()` 取得当前正在编辑的 symbol，遍历 `cv~>shapes`，直接改 label 的 `theLabel` 属性即可，不需要删除重建，位置、字号和方向都不变。

打开目标 **symbol** 窗口，在 CIW 执行下面代码。只需改顶部的替换清单；默认 `applyEdit = nil` 只预览，确认输出后改成 `t` 再运行。

```skill
let((cv rules applyEdit rule count)
  ; Each pair is (old text, new text). Match the entire string.
  rules = '(("AMP_V1"   "AMP_V2")
            ("Rev A"    "Rev B")
            ("AnalogIn" "Analog Input"))
  applyEdit = nil

  cv = geGetEditCellView()
  unless(cv && cv~>cellViewType == "schematicSymbol"
    error("Activate the symbol editor window first.\n")
  )
  when(applyEdit && cv~>mode == "r"
    error("The symbol is read-only. Open it for editing first.\n")
  )

  count = 0
  foreach(fig cv~>shapes
    when(fig~>objType == "label" && fig~>labelType == "normalLabel"
      rule = assoc(fig~>theLabel rules)
      when(rule
        printf("%L -> %L\n" fig~>theLabel cadr(rule))
        when(applyEdit
          fig~>theLabel = cadr(rule)
        )
        count = count + 1
      )
    )
  )
  printf("%s: %d label(s).\n" if(applyEdit then "Applied" else "Preview") count)
)
```

脚本按**整串精确匹配**，所有同名普通 label 都会替换；修改后检查 symbol，再手动保存。它不会重命名电气端口，也会跳过 `[@instanceName]`、`cdsName()` 这类动态 label：它们保存的是表达式，不是实例上显示的文字。

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › geGetEditCellView
- [2] Virtuoso MultiTech Framework User Guide › Example
- [3] Virtuoso Layout Suite SKILL Reference › mptSetLayerColoringMethod › Examples
- [4] Virtuoso Studio Design Environment SKILL Reference › dbGetInstTransform › Examples
- [5] Virtuoso Studio Design Environment SKILL Reference › dbSave
- [6] Virtuoso Studio Design Environment SKILL Reference › dbSave › Arguments
- [7] Cadence Integrators Toolkit Database Reference › dbSave
- [8] Virtuoso Studio Design Environment SKILL Reference › dbOpenPanicCellView › Examples
- [9] 团队 SKILL 脚本 › CreatePinsGeometryEquivalentP
- [10] Virtuoso Studio Design Environment SKILL Reference › Label Attributes
- [11] Virtuoso Schematic Editor User Guide › schSymbolLabelChoices › Example
- [12] Virtuoso Schematic Editor SKILL Functions Reference › defcell › Examples

Agent 轨迹：
```
AGENT TOOL TRACE · 4 STEPS
#1 lookup_api
17ms
geGetEditCellView → 4 段 (official)
#2 lookup_api
10ms
dbSave → 4 段 (official)
#3 search_kb
734ms
[theLabel, labelType, NLPLabel, ILLabel] → 8 段 · hybrid
#4 search_kb
851ms
[schematicSymbol, cellViewType, shapes] → 8 段 · hybrid
```


Q068
问题：在 Virtuoso 中，如何用 SKILL 把当前选中的 textDisplay 对象转换为普通 label？

回答：
```skill
procedure(CCFselTextToLabels()
  let((cv txt lab (count 0))
    cv = geGetEditCellView()
    unless(cv
      error("No edit cellview.\n")
    )
    foreach(td geGetSelSet()
      when(td~>objType == "textDisplay" && td~>cellView == cv
        ; Copy the stored text literally, without evaluating expressions.
        txt = td~>text
        if(stringp(txt) && txt != "" then
          lab = dbCreateLabel(cv td~>lpp td~>xy txt td~>justify
                              td~>orient td~>font td~>height)
          if(lab then
            if(dbDeleteObject(td) then
              count = count + 1
            else
              dbDeleteObject(lab)
              warn("Could not replace textDisplay %L.\n" td)
            )
          else
            warn("Could not create label for textDisplay %L.\n" td)
          )
        else
          warn("Skipping textDisplay %L: no text to copy.\n" td)
        )
      )
    )
    count
  )
)

CCFselTextToLabels()
```

Virtuoso 语法通过

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › geGetEditCellView
- [2] Virtuoso MultiTech Framework User Guide › Example
- [3] Virtuoso Layout Suite SKILL Reference › mptSetLayerColoringMethod › Examples
- [4] Virtuoso Studio Design Environment SKILL Reference › dbGetInstTransform › Examples
- [5] Virtuoso Studio Design Environment SKILL Reference › dbDeleteObject
- [6] Virtuoso Studio Design Environment SKILL Reference › dbDeleteObject › Arguments
- [7] 团队 SKILL 脚本 › CreatePinsCreateSelectedWirePin
- [8] 团队 SKILL 脚本 › CreatePinsPromotePinsInBBox
- [9] Virtuoso Studio Design Environment SKILL Reference › geGetSelSet
- [10] Virtuoso Studio Design Environment SKILL Reference › dbLayerAnd › Examples
- [11] 团队 SKILL 脚本 › 尾部设置2
- [12] Virtuoso Schematic Editor SKILL Functions Reference › schIgnore › Examples

Agent 轨迹：
```
AGENT TOOL TRACE · 8 STEPS
#1 lookup_api
12ms
geGetEditCellView → 4 段 (official)
#2 lookup_api
6ms
dbDeleteObject → 4 段 (official)
#3 lookup_api
7ms
geGetSelSet → 4 段 (official)
#4 lookup_api
4ms
dbCreateLabel → 4 段 (official)
#5 search_kb
653ms
[textDisplay, theLabel, dbCreateLabel, displayedText] → 8 段 · hybrid
#6 check_skill
164ms
syntax → PASS
#7 search_kb
1239ms
[textDisplay, text, assocType, isValueVisible] → 8 段 · hybrid
#8 search_kb
2072ms
[textDisplay, displayed text, theLabel, text] → 8 段 · hybrid
```


Q069
问题：能否用 SKILL 实现：在已打开的 schematic 中按 Ctrl+R 弹出窗口输入如 M1 的名称，然后依次点击 instance，使其自动改名为 M1、M2、M3……，按 Esc 退出？

回答：
; Save as seqRename.il and load it in the CIW with load("seqRename.il").
; In an editable schematic, press Ctrl+R, enter M1, then click instances.
; Esc ends the command. Completed renames are kept but are not saved.

procedure(SRnextName(name)
  let((n digit head)
    n = strlen(name)
    digit = substring(name n 1)
    if(rexMatchp("^[0-9]$" digit) then
      head = substring(name 1 n-1)
      if(digit == "9" then
        strcat(SRnextName(head) "0")
      else
        strcat(head sprintf(nil "%d" atoi(digit)+1))
      )
    else
      strcat(name "1")
    )
  )
)

procedure(SRgetForm()
  unless(boundp('SRrenameForm) && SRrenameForm
    hiCreateAppForm(
      ?name 'SRrenameForm
      ?formTitle "Rename Instances in Click Order"
      ?fields list(
        hiCreateStringField(
          ?name 'SRfirstName
          ?prompt "First instance name"
          ?value "M1"
        )
      )
      ?buttonLayout 'OKCancel
      ?dialogStyle 'modal
      ?dontBlock nil
    )
  )
  SRrenameForm
)

procedure(SRonPoint(win points)
  let((state cv inst target owner seen oldName)
    state = get('SRclickRename 'session)
    when(state && points
      cv = state['cv]
      target = state['nextName]
      seen = state['seen]
      cond(
        (win != state['win] || geGetEditCellView(win) != cv
          printf("Click in the original schematic window.\n")
        )
        (cv~>mode == "r"
          printf("The schematic is read-only. Press Esc to exit.\n")
        )
        (t
          inst = gePointToFig(win t car(last(points)))
          cond(
            (!inst || inst~>objType != "inst" || inst~>cellView != cv
              printf("Click the instance body. Next name: %s\n" target)
            )
            (rexMatchp("[<>,]" inst~>name)
              printf("Array or grouped instance skipped. Next name: %s\n" target)
            )
            (seen[inst]
              printf("Already numbered. Next name: %s\n" target)
            )
            (t
              owner = dbFindAnyInstByName(cv target)
              oldName = inst~>name
              cond(
                (owner && owner != inst
                  printf("%s is in use. No change; next name is still %s.\n"
                    target target)
                )
                (oldName == target ||
                   (errset(inst~>name = target t) && inst~>name == target)
                  seen[inst] = t
                  state['nextName] = SRnextName(target)
                  printf("%s -> %s. Next: %s\n"
                    oldName target state['nextName])
                )
                (t
                  printf("Rename failed. Next name is still %s.\n" target)
                )
              )
            )
          )
        )
      )
    )
  )
)

procedure(SRonDone(win completed points)
  putprop('SRclickRename nil 'session)
  printf("Click renaming ended.\n")
)

procedure(SRclickRename()
  let((win cv form firstName state)
    win = hiGetCurrentWindow()
    cv = when(win geGetEditCellView(win))
    cond(
      (get('SRclickRename 'session)
        printf("Renaming is already active. Press Esc before restarting.\n")
      )
      (!cv || cv~>cellViewType != "schematic" || cv~>mode == "r"
        printf("Open a writable schematic before starting this command.\n")
      )
      (t
        form = SRgetForm()
        when(hiDisplayForm(form)
          firstName = form->SRfirstName->value
          if(rexMatchp("^[A-Za-z][A-Za-z0-9_]*[0-9]$" firstName) then
            state = makeTable("SRsession" nil)
            state['win] = win
            state['cv] = cv
            state['nextName] = firstName
            state['seen] = makeTable("SRseen" nil)
            putprop('SRclickRename state 'session)
            printf("First name: %s. Click an instance body; Esc to finish.\n"
              firstName)
            unless(errset(
              enterPoints(
                ?prompts list("Click an instance body; press Esc to finish.")
                ?addPointProc "SRonPoint"
                ?doneProc "SRonDone"
                ?cmdName "Click Rename Instances"
              )
              t
            )
              putprop('SRclickRename nil 'session)
            )
          else
            printf("Use a name starting with a letter and ending in digits, e.g. M1 or BUF09.\n")
          )
        )
      )
    )
  )
)

hiSetBindKey("Schematics" "Ctrl<Key>r" "SRclickRename()")

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence User Interface SKILL Reference › enterPoints
- [2] Cadence User Interface SKILL Reference › enterPoints › Arguments
- [3] Cadence User Interface SKILL Reference › enterPoint
- [4] Virtuoso Studio Design Environment SKILL Reference › gePointToFig
- [5] Virtuoso Studio Design Environment SKILL Reference › gePointToFig › Examples
- [6] Virtuoso Layout Suite SKILL Reference › rdeInspect
- [7] Cadence User Interface SKILL Reference › hiSetBindKey
- [8] Cadence User Interface SKILL Reference › hiSetBindKey › Arguments
- [9] Cadence User Interface SKILL Reference › hiSetBindKey › Examples
- [10] Cadence User Interface SKILL Reference › hiSetBindKeys › Values Returned
- [11] Virtuoso Studio Design Environment SKILL Reference › geGetEditCellView
- [12] Virtuoso MultiTech Framework User Guide › Example

Agent 轨迹：
```
AGENT TOOL TRACE · 18 STEPS
#1 lookup_api
10ms
enterPoints → 4 段 (official)
#2 lookup_api
3ms
gePointToFig → 3 段 (official)
#3 lookup_api
17ms
hiSetBindKey → 4 段 (official)
#4 lookup_api
42ms
geGetEditCellView → 4 段 (official)
#5 lookup_api
2709ms
hiGetString → 1 段 (missing)
#6 lookup_api
5ms
geWindowToEditPoint → 4 段 (official)
#7 lookup_api
6ms
dbFindAnyInstByName → 4 段 (official)
#8 lookup_api
38ms
hiGetCurrentWindow → 4 段 (official)
#9 lookup_api
13ms
hiCreateStringField → 4 段 (official)
#10 lookup_api
10ms
hiDisplayForm → 4 段 (official)
#11 lookup_api
1301ms
hiGetStringDialog → 0 段 (missing)
#12 lookup_api
9ms
hiCreateAppForm → 4 段 (official)
#13 search_kb
1137ms
[gePointToFig, point, window] → 6 段 · hybrid
#14 search_kb
1557ms
[enterPoints, addPointProc, pointList] → 7 段 · hybrid
#15 search_kb
2115ms
[instance, rename, schRenameInst] → 7 段 · hybrid
#16 search_kb
1098ms
[instance, name, settable] → 6 段 · hybrid
#17 search_kb
1291ms
[doneProc, windowId, pointList] → 8 段 · hybrid
#18 search_kb
1498ms
[hiCreateAppForm, modal, OKCancel] → 8 段 · hybrid
```


Q070
问题：In SKILL, how can a batch of function names, such as a list returned by listFunctions, be written line by line into a single output file opened with outfile?

回答：
Open the file once, then use `foreach` to write each name to the same port. The `\n` puts each name on its own line.

```skill
let((path names port)
  path = "./functions.txt"
  names = listFunctions("^db")
  port = outfile(path "w")
  unless(port
    error("Cannot open %s for writing\n" path)
  )
  foreach(name names
    fprintf(port "%s\n" name)
  )
  close(port)
)
```

Use `"w"` to overwrite the file or `"a"` to append to it.

Virtuoso 语法通过

**参考手册出处：**
- [1] Cadence SKILL Development Reference › listFunctions
- [2] Cadence SKILL Development Reference › listFunctions › Description
- [3] Cadence SKILL Development Reference › listAlias › Examples
- [4] Cadence SKILL Development Reference › printFunctions › Examples
- [5] Cadence SKILL Language Reference › foreach
- [6] Cadence SKILL Language Reference › foreach › Description
- [7] Cadence SKILL Language Reference › foreachs
- [8] Cadence SKILL Language Reference › foreachs › Value Returned
- [9] Cadence SKILL Language Reference › fprintf
- [10] Cadence SKILL Language Reference › fprintf › Description
- [11] Virtuoso Unified Custom Constraints SKILL Reference › Print a Report File with all Constraints in the Cache
- [12] Cadence SKILL Language Reference › outfile

Agent 轨迹：
```
AGENT TOOL TRACE · 5 STEPS
#1 lookup_api
6ms
listFunctions → 4 段 (official)
#2 lookup_api
30ms
foreach → 4 段 (official)
#3 lookup_api
14ms
fprintf → 4 段 (official)
#4 lookup_api
7ms
outfile → 4 段 (official)
#5 lookup_api
56ms
close → 4 段 (official)
```


Q073
问题：SKILL 函数 dbGetNetShapes 的参数和返回值是什么？

回答：
Virtuoso IC23.1 的官方 SKILL 手册未收录 `dbGetNetShapes`，因此没有可核实的参数签名或返回值。如果它来自项目脚本，应以该脚本中的函数定义为准。

要取得某个网络直接关联的图元，官方文档使用 **`netId~>figs`**。这里的 `netId` 是网络的数据库对象 ID，不是网络名字符串；该表达式返回**图元对象 ID 的列表**，没有关联图元时返回 `nil`。

**参考手册出处：**
- [1] Virtuoso Studio Design Environment SKILL Reference › dbAddFigToNet
- [2] Virtuoso Studio Design Environment SKILL Reference › dbSubFigFromNet
- [3] Virtuoso Studio Design Environment SKILL Reference › dbGetPinFigName
- [4] Virtuoso Studio Design Environment SKILL Reference › dbGetPinFigAccessDirection
- [5] Virtuoso Studio Design Environment SKILL Reference › dbGetPinFigPlacementStatus
- [6] Virtuoso Layout Suite SKILL Reference › lntAddTrace › Examples
- [7] Virtuoso Studio Design Environment SKILL Reference › ccGetFromFig

Agent 轨迹：
```
AGENT TOOL TRACE · 2 STEPS
#1 lookup_api
549ms
dbGetNetShapes → 0 段 (missing)
#2 search_kb
1029ms
[dbGetNetShapes, net, figs, figures] → 7 段 · hybrid
```


Q074
问题：Which SKILL functions were added in Virtuoso IC25.1 compared to IC23.1?

回答：
现有资料不足以确认具体哪些函数是新版新增的。检索到的自定义约束函数在旧版手册中已有记录；新版公告介绍了设计和仿真功能，但没有列出对应的脚本函数名。

若要得到准确清单，应固定两个版本的具体补丁号，在相同产品范围内比较随安装提供的官方函数索引，排除用户自定义条目。只出现在新版索引中的名称属于“新版新增收录”；要断定函数本身首次引入于哪个版本，还需核对相应的发行说明。

**参考手册出处：**
- [1] Cadence SKILL Language User Guide › Assigning a New Function Binding (putd)
- [2] 已核对技术案例 · IC25.1 ISR4 › IC25.1 ISR4 官方公告中的 ADE 和波形改进有哪些
- [3] Virtuoso Unified Custom Constraints SKILL Reference › Customizing the RAP Finders: New Functions
- [4] Cadence SKILL Language Reference › putd › Examples
- [5] Cadence SKILL IDE User Guide › Promoting Standard Format Messages
- [6] 网络搜索 › Virtuoso Studio IC25.1: Explore the New Features - One Byte at a Time - Analog/Custom Design - Cadence Blogs - Cadence Community
- [7] 网络搜索 › Virtuoso Studio IC25.1 Now Available - Analog/Custom Design - Cadence Blogs - Cadence Community
- [8] 网络搜索 › Virtuoso Studio IC25.1 ISR5 Now Available - Analog/Custom Design - Cadence Blogs - Cadence Community
- [9] 网络搜索 › Virtuoso Studio IC25.1 ISR2 Now Available - Analog/Custom Design - Cadence Blogs - Cadence Community
- [10] 网络搜索 › Virtuoso Studio IC25.1 ISR7 Now Available - Analog/Custom Design - Cadence Blogs - Cadence Community
- [11] 网络搜索 › SKILL Language Programming Training Course | Cadence
- [12] 网络搜索 › SKILL Language Programming S2: Debugging, Design Data and Customization for Virtuoso AI Studio Training Course | Cadence

Agent 轨迹：
```
AGENT TOOL TRACE · 6 STEPS
#1 search_kb
1397ms
[IC25.1, SKILL, new functions, What's New] → 6 段 · hybrid
#2 web_search
1513ms
"site:community.cadence.com IC25.1 "SKILL function" introduce" → 5 条
#3 web_search
3198ms
"Cadence Virtuoso IC25.1 SKILL "new SKILL functions" function" → 3 条
#4 web_search
7083ms
"Cadence Virtuoso IC25.1 cdsFinder SKILL API Finder compare v" → 0 条
#5 search_kb
1426ms
[cdsFinder, SKILL API Finder, new functions, release] → 8 段 · hybrid
#6 search_kb
821ms
[finder, Cadence Data, functionArea, fnd] → 8 段 · hybrid
```


Q075
问题：leHiCreateRect 函数的 ?snapToGrid 参数默认值是多少？

回答：
在 Virtuoso IC23.1 中，`leHiCreateRect` **没有 `?snapToGrid` 参数**，因此不存在该参数的默认值。官方签名为 `leHiCreateRect([w_windowId])`，唯一可选参数是窗口 ID；省略时使用当前窗口。

**参考手册出处：**
- [1] Virtuoso Layout Suite SKILL Reference › leHiCreateRect
- [2] Virtuoso Layout Suite XL: Basic Editing User Guide › Tap Form
- [3] Virtuoso Layout Suite XL: Basic Editing User Guide › Create Rectangle Form
- [4] Virtuoso Layout Suite SKILL Reference › Basic Layout Editing SKILL Function and Menu Command Mappings

Agent 轨迹：
```
AGENT TOOL TRACE · 1 STEPS
#1 lookup_api
3ms
leHiCreateRect → 4 段 (official)
```


Q076
问题：SKILL 的 strSplit 函数怎么按逗号把字符串拆成 list？

回答：
【超时】超过 3 分钟仍在生成，未重试、未中断；之后系统自行生成完毕，页面显示耗时 286.9s。以下为其最终生成的回答原文：
用 `parseString`，第二个参数写 `","`，返回字符串列表：

```skill
parseString("M1,M2,M3" ",")
; => ("M1" "M2" "M3")
```

默认跳过空字段；如果要保留空字段，第三个参数传 `t`：

```skill
parseString("M1,,M3," "," t)
; => ("M1" "" "M3" "")
```

Virtuoso 试跑通过

**参考手册出处：**
- [1] Cadence SKILL Language Reference › parseString
- [2] Cadence SKILL Language Reference › parseString › Description
- [3] Cadence SKILL Language Reference › parseString › Examples
- [4] Virtuoso Layout Suite XL: Basic Editing User Guide › Object Creation FAQs › How do I create pins by reading data from a text file?

Agent 轨迹：
```
AGENT TOOL TRACE · 3 STEPS
#1 lookup_api
810ms
strSplit → 0 段 (missing)
#2 lookup_api
6ms
parseString → 4 段 (official)
#3 check_skill
144ms
run → PASS
```


Q077
问题：How do I use leHiDeleteAllLabels to delete all labels in the current cellview?

回答：
`leHiDeleteAllLabels` is not documented in the IC23.1 SKILL reference and was not defined in the IC23.1 session I checked. To delete all label shapes, make the target layout the active edit window, open it for editing, and run this in the CIW:

```skill
let((cv labels count)
  cv = geGetEditCellView()
  unless(cv error("No active edit cellview."))
  when(cv~>mode == "r" error("The edit cellview is read-only."))
  labels = setof(fig cv~>shapes fig~>objType == "label")
  count = 0
  foreach(fig labels
    when(dbDeleteObject(fig) count = count + 1)
  )
  printf("Deleted %d labels from %s/%s/%s.\n"
         count cv~>libName cv~>cellName cv~>viewName)
)
```

This affects only the **current edit cellview**. It deletes `label` shapes on every layer, including pin labels stored as `label` shapes, but leaves `textDisplay` objects and labels inside child instances untouched. The script does not save; review the layout before saving.

Virtuoso 试跑通过

**参考手册出处：**
- [1] Virtuoso Layout Suite XL: Basic Editing User Guide › Finding and Replacing Text of Labels
- [2] Virtuoso Layout Suite XL: Connectivity Driven Editing User Guide › Creating Pin Labels During Layout Generation
- [3] Virtuoso Layout Suite XL: Connectivity Driven Editing User Guide › Set Pin Label Text Style Form › Related Topics
- [4] Virtuoso Layout Suite SKILL Reference › leExportLabel
- [5] Virtuoso Layout Suite XL: Basic Editing User Guide › Generating Labels Using the Scan Line › Labeling Selected Objects
- [6] Virtuoso Layout Suite XL: Connectivity Driven Editing User Guide › Connectivity from Attached Labels to Consider During Extraction
- [7] Virtuoso Studio Design Environment SKILL Reference › dbDeleteObject
- [8] Virtuoso Studio Design Environment SKILL Reference › dbDeleteObject › Arguments
- [9] 团队 SKILL 脚本 › CreatePinsCreateSelectedWirePin
- [10] 团队 SKILL 脚本 › CreatePinsPromotePinsInBBox
- [11] Virtuoso Studio Design Environment SKILL Reference › geGetEditCellView
- [12] Virtuoso MultiTech Framework User Guide › Example

Agent 轨迹：
```
AGENT TOOL TRACE · 5 STEPS
#1 lookup_api
324ms
leHiDeleteAllLabels → 0 段 (missing)
#2 search_kb
881ms
[leHiDeleteAllLabels, labels, layout] → 7 段 · hybrid
#3 lookup_api
6ms
dbDeleteObject → 4 段 (official)
#4 lookup_api
13ms
geGetEditCellView → 4 段 (official)
#5 check_skill
208ms
run → PASS
```


Q078
问题：layout 环境变量 autoSaveInterval 的默认值是多少？

回答：
在 Virtuoso IC23.1 测试环境中，`layout` 下未注册 `autoSaveInterval`，因此没有数值默认值。可在 CIW 用 `envGetDefVal("layout" "autoSaveInterval")` 核对。

如果你指的是 `dbSetAutoSave` 的自动保存间隔，其默认值是 **300 秒（5 分钟）**，自动保存默认关闭。

（注：这是网上来的资源，可能不准确）

**参考手册出处：**
- [1] Virtuoso Layout Suite SKILL Reference › apPlaceAutoMatureNode
- [2] Virtuoso ADE SKILL Reference › calcValForRel › Description
- [3] Calibre DESIGNrev Layout Viewer User's Manual › Arguments
- [4] Cadence SKILL Language Reference › compareTime
- [5] Virtuoso Studio Design Environment SKILL Reference › dbSetAutoSave › Arguments
- [6] Cadence SKILL Language User Guide › System Environment
- [7] Virtuoso ADE SKILL Reference › calcVal › Arguments
- [8] Cadence User Interface SKILL Reference › envGetDefVal
- [9] Cadence User Interface SKILL Reference › Cdsenv Editor Functions
- [10] 网络搜索 › 告别鼠标手！用Virtuoso Layout Editor纯键盘流画版图是一种怎样的 ...
- [11] 网络搜索 › IDE工程迁移：构建可复现、可审计的跨平台开发环境原创 - CSDN博客
- [12] 网络搜索 › Cadence Virtuoso配置文件全解析：.cdsinit与cds.lib从入门到实战原创

Agent 轨迹：
```
AGENT TOOL TRACE · 5 STEPS
#1 search_kb
817ms
[autoSaveInterval, layout, default, minutes] → 7 段 · hybrid
#2 lookup_api
127ms
autoSaveInterval → 0 段 (missing)
#3 lookup_api
3ms
envGetDefVal → 2 段 (official)
#4 web_search
6938ms
"Cadence Virtuoso "autoSaveInterval" layout .cdsenv default" → 4 条
#5 check_skill
155ms
run → PASS
```


Q079
问题：What is the syntax of the minSpacingRule statement in the technology file?

回答：
In a Cadence Virtuoso ASCII technology file, the keyword is `minSpacing`, not `minSpacingRule`. Place the rule in the constraint group’s `spacings` section. The basic syntax is:

```text
( minSpacing "layer1" distance )
( minSpacing "layer1" "layer2" distance )
```

Use one layer name for spacing between shapes on the same layer, or two for spacing between layers. For example, `( minSpacing "M1" 0.14 )` specifies a minimum M1-to-M1 spacing of 0.14 µm.

网络参考代码，未执行；函数参数、依赖及适用版本需另行核对。

（注：这是网上来的资源，可能不准确）

**参考手册出处：**
- [1] Design Data Translators Reference › Layers › Cut Layer
- [2] Virtuoso Studio Design Environment Adoption Guide › Mapping CDB Physical Technology File Rules to OpenAccess Constraints › CDB Rules with Proper Syntax and Name
- [3] Virtuoso Technology Data ASCII Files Reference › Differences in the Syntax of multipartPathTemplates and rodCreatePath
- [4] Design Data Translators Reference › BEGINEXT Statement
- [5] Virtuoso Technology Data User Guide › Starting the Techfile IDE
- [6] 网络搜索 › To change MinSpacing rule in DRD when length of metal1 is large - Custom IC SKILL - Cadence Technology Forums - Cadence Community
- [7] 网络搜索 › Warning in technology file (mfgGridResolution). - Custom IC Design - Cadence Technology Forums - Cadence Community
- [8] 网络搜索 › How to get metal spacing rules in skill - Custom IC SKILL - Cadence Technology Forums - Cadence Community
- [9] 网络搜索 › Voltage Dependent Spacing Rule (VDR) Flow: An Introduction
- [10] 网络搜索 › The ReadCdsTech keyword
- [11] Virtuoso Abstract Generator User Guide › Physical Rules
- [12] Design Data Translators Reference › SPACING Section

Agent 轨迹：
```
AGENT TOOL TRACE · 4 STEPS
#1 lookup_api
127ms
minSpacingRule → 0 段 (missing)
#2 search_kb
1072ms
[minSpacingRule, technology file, syntax] → 6 段 · hybrid
#3 web_search
704ms
"technology file "minSpacingRule" syntax Cadence" → 5 条
#4 search_kb
727ms
[minSpacing, spacings, layer2, constraintGroups] → 8 段 · hybrid
```


## 运行记录

- 开始时间：2026-12-09 23:40（UTC+9）接到任务；约 23:50 开始逐题提问。
- 中断：2026-12-10 00:34（UTC+9）完成 Q001–Q044 后暂停（用户 00:31 要求凌晨 3 点再继续）。
- 续跑：2026-12-10 03:09（UTC+9）由定时任务从 Q045 继续。
- 结束时间：2026-12-10 03:58（UTC+9），77/77 题已记录（回答 + 出处 + Agent 轨迹）。
- 使用的模型/设置：高级模型开启、全部领域，全程未切换普通模型。每题新建会话，问题原文原样发送，回答用「导出 MD」导出。
- 题号说明：题单共 77 题，编号为 Q001–Q070、Q073–Q079（无 Q071、Q072）。
- 【反问】：无
- 【错误】：Q054（系统回答：“本次生成的 SKILL 代码未通过 Virtuoso 语法检查，代码已暂缓发送。”，未重试）
- 【超时】：Q050（3 分钟时仍在生成，页面最终显示耗时 293.9s）、Q076（3 分钟时仍在生成，页面最终显示耗时 286.9s）。两题均未重试、未中断，系统之后自行生成完毕，已保留其最终回答原文并在回答开头标注【超时】。
- 过程备注：Q050 超时期间系统占用账号（发送新问题返回 429「你有一个问题还在回答中」），待其结束后继续 Q051，未并行。
