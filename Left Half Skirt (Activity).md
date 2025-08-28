# 左半边裙子的内容 / Content of the Left Half Skirt

添加了许多动作，数了一下好像有 129 个 🤔  
Added many actions, counted, seems to have 129 of them 🤔

- **手部穿戴"猫爪无指手套"** 会增加抓挠的动作。  
  **Wearing "cat pawless gloves" on hands** will add more scratching actions.

- **穿戴"触手"** 会增加一些摸摸的动作。  
  **Wearing "tentacles"** will add some touch actions.

- **身处"重型狗窝"** 会增加额外的动作。  
  **Being in a "heavy dog kennel"** will add additional actions.

- **身上有尾巴** 会增加摇尾巴的动作。  
  **Having a tail** will add tail wagging actions.

---

## 互动动作 / Interactive Actions

### 食物相关 / Food Related

你可以将嘴里的 棒棒糖、烤鱼、鸡腿、煎包、蛋糕卷 等食物吃掉。  
You can eat food such as lollipops, grilled fish, chicken legs, fried buns, and cake rolls in your mouth.

吃掉食物会填充肚子，在吃饱之后就不能继续吃了。  
Eating food will fill your stomach, and you can't continue eating after you're full.

肚子的填满程度会自然降低，大概需要10分钟，你的肚子就会从饱变成空的。这个机制是为了表现一种，“吃东西不能吃太快”的感觉。  
The fullness of your stomach will naturally decrease, and it takes about 10 minutes for your stomach to go from full to empty. This mechanism is designed to convey a sense of "you can't eat too quickly."

此外，你可以将其他人嘴里的食物咬到自己的嘴里。[[P]](#物品权限--item-permission)  
In addition, you can bite food from other people's mouths into your own.

你也可以把嘴里的食物喂到其他人嘴里。[[P]](#物品权限--item-permission)  
You can also feed food from your mouth to other people's mouths.

你也可以把手里的食物塞进别人的嘴里。[[P]](#物品权限--item-permission)  
You can also stuff food from your hands into other people's mouths.

### “食物”相关 / "Food" Related

你可以舔干净对方身体部位的溅射液体。[[P]](#物品权限--item-permission)  
You can lick off splattered liquids from other people's body parts.

此动作包括脸、胸口、肚子等多个部位，对应溅射液体的多个位置。  
This action includes multiple body parts such as face, chest, and stomach, corresponding to splattered liquids in various locations.

如此舔掉液体会移除对应位置的溅射液体展示，并且会稍微让肚子更填满一些。  
Licking off the liquid in this way will remove the splattered liquid display from the corresponding position and will slightly fill the stomach more.

### 剪刀相关 / Scissors Related

你可以用剪刀移除对方穿着的衣物。[[P]](#物品权限--item-permission)  
You can use scissors to remove the clothing worn by others.

动作位置与衣物对照关系如下：  
The correspondence between action positions and clothing is as follows:

| 位置 | body slot | 衣物       | cloth      |
| ---- | --------- | ---------- | ---------- |
| 头部 | head      | 帽子       | hat        |
| 嘴部 | mouth     | 面具       | mask       |
| 躯干 | torso     | 上衣       | cloth      |
| 大腿 | legs      | 下衣       | bottom     |
| 手臂 | arms      | 手套       | gloves     |
| 胸部 | chest     | 文胸、束腰 | bra/corset |
| 脚踝 | ankles    | 袜子       | socks      |
| 脚   | feet      | 鞋子       | shoes      |


## 物品权限 / Item Permission

[[P]](#物品权限--item-permission)：此动作必须有相关物品权限才能生效。This action requires relevant item permissions to take effect.

---


## 链接分享 / Link Sharing

添加了嵌入链接分享，目前支持以下平台：  
Added embedded link sharing, currently supports the following platforms:

- bilibili  
- 网易云音乐 (NetEase Cloud Music)  
- YouTube  
- Pornhub  

在房间内输入 `分享/链接` 可以查看使用说明，例如：  
Enter `分享/链接` in the room to view usage instructions, for example:

![](https://emdsa2.github.io/-mod/wiki/嵌入链接.png)

---

## 对话翻译 / Conversation Translation

### 翻译收到的消息 / Translate Received Messages

添加了对话翻译功能。  
Added conversation translation.

- 举例：你可以使用 **"未来耳机"** 制作一件物品，并在描述中写上方括号括起来的语言缩写，例如 `[zh]`。  
  Example: You can craft an item using **"futuristic headphones"** and write the language abbreviation in square brackets in the description, such as `[zh]`.

![](https://emdsa2.github.io/-mod/wiki/耳机翻译.png) 

在做好制作物品后，使用物品时，物品的信息提示中会有额外一条表示这个物品具有的功能。  
When the craft item is ready, before you use it, the item information prompt will have an extra line indicating the function of this item.

![](https://emdsa2.github.io/-mod/wiki/dcd19767-7da8-4d95-ba26-39b801e1e33a.png) 

> **提示 / Tip**  
> 翻译使用 Google API，因此可以使用任何 Google 支持的语言缩写（例如 `[en-US]`、`[sat-Latn]`）。  
> The translation uses Google API, so you can use any language abbreviation supported by Google (e.g., `[en-US]`, `[sat-Latn]`).

- 翻译收到的消息时，翻译后的文本会额外显示一遍，并使用 📞 标记。  
  When translating received messages, the translated text will be displayed again and marked with 📞.

![](https://emdsa2.github.io/-mod/wiki/翻译耳机2.png)

- 该消息仅自己可见，不会发送到聊天室内。  
  This message is only visible to yourself and will not be sent to the chat room.

此外，除了 **"未来耳机"** 外，所有耳朵类物品都可以使用，但可能会影响听力。  
In addition, all ear-related items can be used, but they may hinder hearing.

---

### 翻译自己说的话 / Translate What You Say

- 你可以使用 **"兔兔布偶"** 制作一件物品，并在描述中写上引号括起来的语言缩写，例如 `"zh"`。  
  You can make an item using **"rabbit doll"** and write the language abbreviation in quotes in the description, such as `"zh"`.

- 翻译自己说的话时，翻译后的文本会以聊天消息的形式额外发送一次，并使用 🔊 标记。  
  When translating what you say, the translated text will be sent again as a chat message and marked with 🔊.

- 该消息会发送到聊天室，所有人都能看见。  
  This message will be sent to the chat room and visible to everyone.

其他可用道具包括：**"泰迪熊套装"**、**"狐狸布偶"**、**"土豆"**、**"石头"**、**"手机"** 等。  
Other usable items include: **"teddy bear suit"**, **"fox doll"**, **"potato"**, **"stone"**, **"mobile phone"**, etc.

---

## 侵入式界面翻译 / Invasive GUI Translation

- 添加了 FUSAM、BCX、LSCG、MBS、BCAR+ 的中文翻译。  
  Added Chinese translations for FUSAM, BCX, LSCG, MBS, BCAR+.
  - 由于这些插件本身并没有i18n支持的设计，所以只能通过覆盖原有的文本来实现。  
    Since these plugins themselves are not designed with i18n support, they can only be achieved by hook related GUI and overriding the original text.

- 仅在登录时选择中文或繁体中文时，会启用这些翻译。  
  These translations will only be enabled when Chinese or Traditional Chinese is selected at login.
  - 如果翻译没有启动，你甚至不会加载相关js脚本！不用担心这会影响性能！  
    If the translation is not enabled, you won't even load the related js script! Don't worry, this won't affect performance if not activated!

- 如果发现翻译错误或遗漏，可以在以下渠道反馈：  
  If you find translation errors or omissions, you can report them via:

  - [Discord](https://discord.gg/XkPaAB7F6k)  
  - [GitHub Issues](https://github.com/SugarChain-Studio/echo-activity-ext/issues)

- 如果你是插件作者，希望我们帮你提供相关翻译支持，也可以通过上面的渠道联系我们。
  If you are a plugin author and would like us to provide translation support, you can also contact us through these channels.

---

## 其他 / Others

- 添加了自定义动作 UI 和高潮计数保留的按钮。  
  Added buttons for custom action UI and orgasm count retention.

路径：**设置 - 扩展组件设置 - 动作拓展设置**  
Path: **Settings - Extensions - Action Settings**

![](https://emdsa2.github.io/-mod/wiki/动作拓展设置.png)