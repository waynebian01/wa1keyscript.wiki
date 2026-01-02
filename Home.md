# Skippy
欢迎来到Skippy, Skippy名称灵感来自于游戏<赛博朋克2077>里的智能手枪。

Skippy是在WeakAura插件里写的"光环", 给玩家提供治疗建议并显示在屏幕上。也可以通过Wa1Key向游戏发送按键。本文档旨在向您解释这些选项，以便您能够充分利用该脚本。

Wa1Key使用方法请参考 [Wa1Key项目](https://github.com/wa1key/wa1key)。

## 安装和准备
1. Skippy先在[下载页面](https://github.com/waynebian01/wa1keyscript/releases)下载模块 `Skippy.wa1key`。将Skippy.wa1key移动到 `\module` 文件夹中。

2. 打开游戏, 选择角色并进入游戏,角色可用操控
    * 确保安装了WeakAura插件
    * 游戏为窗口模式

3. 打开程序`Wa1Key.exe`, 点击窗口右侧齿轮打开Wa1Key配置面板。

<img width="401" height="34" alt="win1" src="https://github.com/user-attachments/assets/5f7c31e6-ba5d-4cc5-a5bc-67b6815b985e" />

4. 在`模块`里选择`Skippy`, 任意`热键`里选择`main`,记住自己的`热键`。

<img width="504" height="452" alt="win2" src="https://github.com/user-attachments/assets/b0d5d27b-2a70-4f1c-8ec9-4d8eef5628da" />


5. 点击配置面板里的`编辑模块`, 进入`模块编辑器`界面。

<img width="504" height="452" alt="win3" src="https://github.com/user-attachments/assets/5ba9f1b9-465f-4594-b413-57d8783ea2aa" />

6. 右侧找到对应游戏版本的WA, 点进去后复制`WA字符串`(三连击可以选择所有字符串)。

<img width="1014" height="634" alt="win4" src="https://github.com/user-attachments/assets/92ec168a-7316-4018-8380-95293645a7a4" />

<img width="1019" height="641" alt="win5" src="https://github.com/user-attachments/assets/cc068e86-0570-43d4-b070-9b83247f02e3" />

7. 在游戏里输入`/wa`打开WeakAura插件, 在插件顶部找到并点击`导入`。

<img width="779" height="632" alt="wawin1" src="https://github.com/user-attachments/assets/eda867ad-544e-45ef-96ea-ec5c7f73feb8" />

8. 在导入里粘贴刚刚复制的字符串,然后点击`导入`。

<img width="684" height="612" alt="wawin3" src="https://github.com/user-attachments/assets/74fef8b5-cac7-4bd0-8d0a-33d305af399b" />

9. 导入后可以在游戏界面里看到一个图标(如图)。

<img width="61" height="61" alt="wa1" src="https://github.com/user-attachments/assets/1860b7fa-5870-409c-9f04-f2a27607aede" />

10. 在游戏里输入`/reload`。

11. 重载界面后,Wa1key的面板左上角显示为`准备就绪`。

<img width="401" height="212" alt="key1" src="https://github.com/user-attachments/assets/c8c1b030-4230-4d88-b81a-22dfb09dd3d5" />

12. 点击设置的`热键`, `准备就绪`会切换成绿色的`main`

<img width="403" height="212" alt="key2" src="https://github.com/user-attachments/assets/23de56a5-0957-4dc6-a64d-c4601b221b63" />

恭喜您,一切准备就绪...


## 使用

### 关于输出和坦克
Skippy 一般不提供输出脚本。

如果安装了 *Hekili* 插件, 那么会调用 *Hekili* 的输出循环。

受到Wa1Key的局限性,调用Hekili输出时,只支持`单一快捷键`,也就是说不支持以下按键 

`ALT+快捷键`
`CTRL+快捷键` 
`SHIFT+快捷键`
`ALT+CTRL+快捷键`
`ALT+CTRL+SHIFT+快捷键`

### 关于治疗
治疗职业需要进入`队伍`或者`团队`才会推荐治疗技能, 单人时无法使用。

* 泰坦重铸
    * 奶骑
        * 需要点出天赋[圣光道标](https://www.wowhead.com/wotlk/cn/spell=53563/)
        才能运行，如果需要从10级运行，需要在`WeakAura`插件里的`载入`修改,删除需求天赋。
        * 默认使用[圣光审判](https://www.wowhead.com/wotlk/cn/spell=20271/)
        , 想要切换审判类型,只需手动施放一次
        [圣光审判](https://www.wowhead.com/wotlk/cn/spell=20271/)或
        [智慧审判](https://www.wowhead.com/wotlk/cn/spell=53408/),
        之后就会一直使用此类型审判
        * 当您对队伍的一个单位使用
        [圣光道标](https://www.wowhead.com/wotlk/cn/spell=53563/)或
        [圣洁护盾](https://www.wowhead.com/wotlk/cn/spell=53601/)时,会记住该单位,之后会自动给该单位施放
        [圣光道标](https://www.wowhead.com/wotlk/cn/spell=53563/)或
        [圣洁护盾](https://www.wowhead.com/wotlk/cn/spell=53601/)
        * 脚本还会使用以下技能:
        [圣光术](https://www.wowhead.com/wotlk/cn/spell=56539/),
        [圣光闪现](https://www.wowhead.com/wotlk/cn/spell=48785/),
        [神圣震击](https://www.wowhead.com/wotlk/cn/spell=48825/),
        [神恩术](https://www.wowhead.com/wotlk/cn/spell=20216/),
        [智慧圣印](https://www.wowhead.com/wotlk/cn/spell=20166/),
        [纯净术](https://www.wowhead.com/wotlk/cn/spell=1152/),
        [清洁术](https://www.wowhead.com/wotlk/cn/spell=4987)。
        * `WeakAura`插件内的`自定义选项`调整
        [圣光术](https://www.wowhead.com/wotlk/cn/spell=56539/),
        [圣光闪现](https://www.wowhead.com/wotlk/cn/spell=48785/),
        [神圣震击](https://www.wowhead.com/wotlk/cn/spell=48825/)
        的阈值,当有队友生命值低于`阈值`就会治疗这个队友
