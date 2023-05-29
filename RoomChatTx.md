# 简介
这个方法提供了一些帮助方法和帮助类，用于简化在房间里添加多段对话的过程。具体效果可以参考TheDroneMaster的梦境对话内容。  
__该页面仅列出public的方法__

# RoomChatTx
具体实现功能的类，请继承该类来添加你自己的对话

## RoomChatTx(Room room, int preWaitCounter, string textprompt = "",int textPromptWait = 0,int textPromptTime = 320)
构造方法  
room：该类初始化时所在的房间  
preWaitCounter：在初始化完成后，进行第一句对话前等待的帧时间  
textprompt：在初始化之前，在房间中展示的提示文本，类似区域名提示。如果留空，则不会进行任何提示文本展示  
textPromptWait：提示文本展示前的等待帧时间  
textPromptTime：提示文本展示的时间

## string Translate(string orig)
使用游戏内的翻译工具翻译字符串

## virtual void AddTextEvents(DialogBox dialogBox)
添加对话事件，需要手动完成实现。  
以下是来自TheDroneMaster的一段示例代码：  
```
public override void AddTextEvents(DialogBox dialogBox)
{
    events.Add(new TextEvent(this, ".  .  .", dialogBox, 0));
    events.Add(new PauseEvent(this, dialogBox, 40));
    events.Add(new TextEvent(this, Translate("Can you hear me little creature?"), dialogBox, extraLingerFactor * 60, SoundID.SL_AI_Talk_1));
    events.Add(new TextEvent(this, Translate("You're now some distance from my chamber, <LINE>this is a perfect opportunity to test the functionality of your backpack!"), dialogBox, extraLingerFactor * 120, SoundID.SL_AI_Talk_2));
    events.Add(new TextEvent(this, Translate("Please wait a moment for me to start the testing process. . ."), dialogBox, extraLingerFactor * 80, SoundID.SL_AI_Talk_3));
    events.Add(new PauseEvent(this, dialogBox, 80));
    events.Add(new TextEvent(this, Translate("Biomass reactor, check.<LINE>Drone port, check.<LINE>Scanning equipment, check.<LINE>Communication equipment, check.<LINE>.  .  ."), dialogBox, extraLingerFactor * 120, SoundID.SL_AI_Talk_4));
    events.Add(new TextEvent(this, Translate("Everything looks normal, how about trying to scan a creature next?"), dialogBox, extraLingerFactor * 80, SoundID.SL_AI_Talk_5));

    base.AddTextEvents(dialogBox);
}
```

## override void Update(bool eu)
更新方法，一般不需要重写该方法。但如果你需要添加新的功能，请记得调用base

## override void Destroy()
销毁方法，一般不需要重写该方法。但如果你需要添加新的功能，请记得调用base

#TextEvent
用于代表单个对话事件的类。一般不需要重写新的。