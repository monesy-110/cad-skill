# AutoLISP 函数与系统变量快速参考（RAG 知识库）

---

## 一、DXF 组码对照表（权威字典）

> 使用 `entget` / `entmod` / `entmake` 修改 CAD 实体时，必须使用以下标准组码。

| 组码 | 含义                        | 类型   | 说明 / 示例值                              |
|------|-----------------------------|--------|--------------------------------------------|
| -1   | 实体名称                    | 只读   | 由系统分配，不可修改                       |
| 0    | 实体类型                    | 字符串 | "LINE" "CIRCLE" "TEXT" "MTEXT" "INSERT"   |
| 1    | 文本内容                    | 字符串 | TEXT / MTEXT 的文字内容                    |
| 2    | 块名称                      | 字符串 | INSERT 图块引用的块名                      |
| 6    | 线型名称                    | 字符串 | "Continuous" "Hidden" "Dashed"            |
| 7    | 文字样式名                  | 字符串 | 如 "Standard" "仿宋"                      |
| 8    | 图层名称                    | 字符串 | 如 "标注" "墙体" "0"                      |
| 10   | 主坐标（起点/圆心/插入点）  | 3D点   | `'(x y z)` 格式                           |
| 11   | 次坐标（终点/对齐点）       | 3D点   | `'(x y z)` 格式                           |
| 40   | 浮点数值                    | 实数   | 文字高度 / 圆半径 / 起始宽度               |
| 41   | 浮点数值                    | 实数   | 结束宽度 / X 比例                          |
| 42   | 浮点数值                    | 实数   | 圆凸度 / 其他参数                          |
| 50   | 起始角度                    | 实数   | 弧度制（圆弧起始角）                       |
| 51   | 结束角度                    | 实数   | 弧度制（圆弧结束角）                       |
| 62   | 颜色编号                    | 整数   | 1=红 2=黄 3=绿 4=青 5=蓝 6=洋红 7=白/黑  |
| 370  | 线宽                        | 整数   | 25 = 0.25mm（单位：0.01mm）                |

---

## 二、核心函数速查

### 选择集操作
```lisp
(ssget)                                       ; 交互式选择（提示用户框选）
(ssget "X" filter-list)                       ; 按条件从全图筛选（不打断用户）
(ssget "X" '((0 . "LINE") (8 . "0")))         ; 自动过滤：所有0图层上的直线
(sslength ss)                                 ; 获取选择集中对象数量
(ssname ss index)                             ; 获取第n个对象实体名（索引从0开始）
```

### 实体数据操作
```lisp
(entget ename)           ; 获取实体 ename 的 DXF 属性关联表
(entmod alist)           ; 用修改后的关联表更新实体
(entmake alist)          ; 根据关联表创建新实体
(entdel ename)           ; 删除实体
(entupd ent)             ; 刷新关联数据（修改多段线顶点等复杂实体后调用）
(entsel "\n选择对象: ")  ; 提示用户单选一个对象，返回 (实体名 点)
(entnext)                ; 遍历图形数据库中的下一个实体
```

### 关联表数据提取与修改
```lisp
(assoc code entdata)                                        ; 提取指定组码的数据对（含组码）
(cdr (assoc 8 entdata))                                     ; 只取图层值（去掉组码）
(subst (cons 8 "新图层") (assoc 8 entdata) entdata)         ; 替换图层属性
(subst (cons 40 2.5)     (assoc 40 entdata) entdata)        ; 替换文字高度
```

### VLA 对象操作（ActiveX，需先执行 vl-load-com）
```lisp
(vl-load-com)                               ; 加载 ActiveX 支持（必须先调用）
(vlax-ename->vla-object ename)              ; 传统实体名转为 VLA 对象
(vla-get-Layer obj)                         ; 获取图层属性
(vla-put-Layer obj "WALL")                  ; 修改图层属性
(vlax-get-property obj 'Property)           ; 获取属性（通用方式）
(vlax-put-property obj 'Property val)       ; 修改属性（通用方式）
```

### 用户输入
```lisp
(getpoint "\n指定点: ")       ; 获取用户鼠标点击的坐标点
(getreal "\n输入数值: ")      ; 获取用户输入的实数
(getint "\n输入整数: ")       ; 获取用户输入的整数
(getstring "\n输入字符串: ")  ; 获取用户输入的字符串
(getkword "\n输入 [Y/N]: ")   ; 获取关键字输入（配合 initget 使用）
(getvar "CLAYER")             ; 获取系统变量值（当前图层）
(setvar "CLAYER" "标注")      ; 设置系统变量值
```

### 数学与类型转换
```lisp
(rtos num 2 3)          ; 实数转字符串（mode:2=十进制, prec=小数位数）
(atoi str)              ; 字符串转整数
(atof str)              ; 字符串转实数
(itoa 100)              ; 整数转字符串
(angtos ang 0 4)        ; 弧度转角度字符串
(polar pt ang dist)     ; 极坐标：返回距 pt 点，角度 ang、距离 dist 的新坐标点
(+ 1 2) (- 5 3) (* 4 2) (/ 10 3)   ; 四则运算
(sqrt 16)  (abs -5)  (max 1 2 3)  (min 1 2 3)  (rem 10 3)
```

### 字符串操作
```lisp
(strcat "Hello" " " "World")  ; 字符串拼接
(strlen "Hello")               ; 获取字符串长度
(substr "Hello" 1 3)           ; 截取子字符串（从第1位取3个字符）
```

### 条件与循环
```lisp
(if condition true-expr false-expr)    ; 条件判断
(cond (test1 expr1) (test2 expr2))     ; 多分支条件
(repeat n expressions)                 ; 重复执行 n 次
(while condition expressions)          ; 条件循环
(foreach item list expressions)        ; 遍历列表
```

### 图层操作
```lisp
; 检查图层是否存在
(tblsearch "LAYER" "图层名")

; 创建新图层（command 方式，兼容性最好）
(command "_LAYER" "_Make" "新图层名" "")

; 用 VLAX 方式创建图层
(vla-add (vla-get-layers (vla-get-activedocument (vlax-get-acad-object))) "新图层名")
```

### 输出与调试
```lisp
(princ "\n消息")      ; 输出到命令行（\n 手动换行）
(print value)         ; 输出值并换行
(alert "弹出提示框")  ; 弹出对话框
```

---

## 三、重要系统变量

| 变量名    | 说明                      | 示例                            |
|-----------|---------------------------|---------------------------------|
| CLAYER    | 当前图层                  | `(getvar "CLAYER")`             |
| CECOLOR   | 当前颜色                  | `(setvar "CECOLOR" "1")`        |
| CELTYPE   | 当前线型                  | `(setvar "CELTYPE" "Continuous")`|
| CELWEIGHT | 当前线宽                  | `(setvar "CELWEIGHT" 25)`       |
| DIMSCALE  | 标注比例                  | `(getvar "DIMSCALE")`           |
| LUPREC    | 线性单位精度（小数位数）  | `(getvar "LUPREC")`             |
| AUNITS    | 角度单位类型              | `(getvar "AUNITS")`             |
| OSMODE    | 对象捕捉模式              | `(setvar "OSMODE" 0)` （关闭）  |
| CMDECHO   | 命令回显（1开/0关）       | `(setvar "CMDECHO" 0)`          |
| TEXTSIZE  | 默认文字高度              | `(getvar "TEXTSIZE")`           |

---

## 四、完整代码示例库

### 示例1：批量修改选中文字高度和图层
```lisp
(defun c:ChangeTextH (/ ss i ent entdata new_h)
  (setq new_h 2.5)
  (princ "\n请选择需要修改的文字或多行文字: ")
  (setq ss (ssget '((0 . "TEXT,MTEXT"))))
  (if ss
    (progn
      (setq i 0)
      (repeat (sslength ss)
        (setq ent (ssname ss i))
        (setq entdata (entget ent))
        (setq entdata (subst (cons 40 new_h) (assoc 40 entdata) entdata))
        (setq entdata (subst (cons 8 "标注") (assoc 8 entdata) entdata))
        (entmod entdata)
        (setq i (1+ i))
      )
      (princ (strcat "\n成功修改 " (itoa (sslength ss)) " 个文字对象。"))
    )
    (princ "\n未选择任何有效的文字对象。")
  )
  (princ)
)
(defun *error* (msg)
  (if (not (member msg '("Function cancelled" "quit / exit abort")))
    (princ (strcat "\n错误: " msg)))
  (princ))
```

### 示例2：批量将选中对象移至指定图层
```lisp
(defun c:MoveToLayer (/ ss i ent entdata layname)
  (setq layname (getstring "\n请输入目标图层名称: "))
  (if (= layname "") (setq layname "0"))
  (if (not (tblsearch "LAYER" layname))
    (command "_LAYER" "_Make" layname "")
  )
  (princ "\n请选择要移动图层的对象: ")
  (setq ss (ssget))
  (if ss
    (progn
      (setq i 0)
      (repeat (sslength ss)
        (setq ent (ssname ss i))
        (setq entdata (entget ent))
        (setq entdata (subst (cons 8 layname) (assoc 8 entdata) entdata))
        (entmod entdata)
        (setq i (1+ i))
      )
      (princ (strcat "\n已将 " (itoa (sslength ss)) " 个对象移至图层 [" layname "]。"))
    )
    (princ "\n未选择任何对象。")
  )
  (princ)
)
```

### 示例3：在拾取点插入坐标标注文字
```lisp
(defun c:MarkCoord (/ pt x y label)
  (princ "\n请点击需要标注坐标的位置: ")
  (setq pt (getpoint))
  (if pt
    (progn
      (setq x (rtos (car pt) 2 3))
      (setq y (rtos (cadr pt) 2 3))
      (setq label (strcat "X=" x "  Y=" y))
      (command "_TEXT" pt 2.5 0 label)
      (princ (strcat "\n已标注坐标: " label))
    )
    (princ "\n未拾取点，操作取消。")
  )
  (princ)
)
```

---

## 五、常见报错与调试指南（RAG 知识库）

### 1. `; error: malformed list on input`
- **原因**：括号不匹配。这是 90% 的新手错误，通常是少写了右括号 `)` 或多写了左括号 `(`。
- **解决**：在 VLISP 编辑器中，将光标放在最后一个右括号上，按 `Ctrl+]`，检查高亮匹配的左括号在哪里。确保所有的 `defun`, `if`, `progn`, `repeat` 都有对应的闭合括号。

### 2. `; error: no function definition: XXXX`
- **原因**：调用了未定义的函数。
- **解决**：
  1. 检查函数名是否拼写错误（如把 `ssget` 拼成 `sget`）。
  2. 如果调用的是 ActiveX/VLAX 函数（如 `vlax-ename->vla-object`），必须在代码最开头加上 `(vl-load-com)` 来加载扩展库。

### 3. `; error: bad argument type: lentityp nil` / `bad argument type: stringp nil`
- **原因**：参数类型错误。通常是因为 `(entsel)` 或 `(ssget)` 没有选到东西，返回了 `nil`，然后代码强行对 `nil` 进行了操作（如 `entget`）。
- **解决**：在执行操作前，必须加 `if` 判断。例如：`(if (setq ss (ssget)) (progn ... ) (princ "\n未选择对象"))`。

### 4. `; error: Automation Error` / `Description was not provided`
- **原因**：在使用 VLA 对象方法时，对象无效或未正确初始化。
- **解决**：确保在使用 `(vlax-ename->vla-object)` 之前，实体名称是有效的。检查是否遗漏了 `(vl-load-com)`。

### 5. 代码运行了，但图形没有更新 / 捕捉到了错误的点
- **原因**：对象捕捉 (OSNAP) 干扰。
- **解决**：在通过代码获取坐标点（如 `getpoint`）或计算点时，使用 `(setvar "osmode" 0)` 临时关闭对象捕捉，或者在获取点时使用 `(trans pt 1 0)` 进行坐标系转换。更推荐在代码开头保存系统变量，结尾恢复：
  ```lisp
  (setq old_osmode (getvar "osmode"))
  (setvar "osmode" 0)
  ;; ... 你的代码 ...
  (setvar "osmode" old_osmode)
  ```

### 6. 中文乱码问题
- **原因**：AutoCAD 版本与 LISP 文件编码不一致（如 CAD 用 GBK，文件用 UTF-8）。
- **解决**：使用 Windows 记事本或 VS Code 打开 `.lsp` 文件，将编码格式另存为 `ANSI` 或 `GB2312`（针对中文版 CAD）。

### 快速排查表

| 错误信息                     | 原因                         | 解决方案                                       |
|------------------------------|------------------------------|------------------------------------------------|
| `malformed list`             | 括号不匹配                   | VLISP 编辑器中 `Ctrl+]` 检查括号配对           |
| `no function definition`     | 调用了未定义的函数           | 检查拼写；VLAX 函数需先 `(vl-load-com)`         |
| `bad argument type: ...p nil`| 对 nil 值执行了操作          | 加 `(if ss ...)` 判空保护                      |
| `Automation Error`           | VLA 对象无效或未初始化        | 检查实体名有效性，确认已加载 `(vl-load-com)`   |
| 图形未更新 / 捕捉到错误点    | 对象捕捉 (OSNAP) 干扰        | 临时 `(setvar "osmode" 0)` 并结尾恢复          |
| 中文显示为乱码               | 文件编码与 CAD 版本不一致    | 将 `.lsp` 文件另存为 ANSI 或 GB2312 编码       |
| `wrong number of arguments`  | 函数参数个数错误             | 查阅函数文档，检查参数数量                     |
| `null function`              | 变量值为 nil，被当作函数调用 | 检查变量赋值是否成功                           |

---

## 六、建筑/室内 CAD 制图规范与图层标准（RAG 知识库）

> AI 生成图层整理、批量修改属性的脚本时，必须优先使用以下标准图层名和颜色规范。

### 核心图层命名与颜色规范

| 分类       | 图层名     | 颜色      | 线型         | 线宽        | 说明                              |
|------------|------------|-----------|--------------|-------------|-----------------------------------|
| 轴线系统   | A-WALL (AXIS) | 1 (红) | CENTER       | 0.3mm       | 承重墙、核心筒墙体、主要轴线      |
| 建筑构件   | A-DOOR     | 3 (绿)    | Continuous   | 0.15mm      | 所有的门图块及开启线              |
| 建筑构件   | A-WIND     | 3 (绿)    | Continuous   | 0.15mm      | 所有的窗户图块                    |
| 建筑构件   | A-COLS     | 1 (红)    | Continuous   | 0.5mm       | 柱子                              |
| 家具与设施 | A-FURN     | 5 (蓝)    | Continuous   | 0.09mm (或 ByLayer) | 活动家具、卫生洁具、厨房设备 |
| 标注与文字 | A-DIMS     | 2 (黄/白) | Continuous   | 0.09mm      | 所有的尺寸标注                    |
| 标注与文字 | A-TEXT     | 2 (黄/白) | Continuous   | 0.09mm      | 所有的文字说明、引线              |
| 辅助与填充 | A-FLOR     | 8 (深灰)  | Continuous   | ByLayer     | 地面铺装、填充图案 (Hatch)        |
| 辅助与填充 | DEFPOINTS  | 7 (白/黑) | —            | —           | 标注定义点图层，默认不打印        |

### 制图强制规则（AI 生成代码时必须遵守）

1. **严禁在 "0" 图层上绘制最终图形**，"0" 图层仅用于制作图块 (Block) 的基准图层。
2. **图块 (Block) 内部实体属性**（颜色、线型）应设置为 "ByBlock" 或 "ByLayer"，以便通过外部图层统一控制。
3. **尺寸标注必须放在专门的标注图层**（如 A-DIMS），且标注样式必须关联该图层。
4. **打印样式 (CTB) 映射原则**：
   - 颜色 1-6 → 粗实线（0.3-0.5mm）
   - 颜色 7-9 → 细实线（0.09-0.15mm）
   - 颜色 8/9/250-255 → 极细线或不打印
