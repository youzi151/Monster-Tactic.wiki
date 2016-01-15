[用到的script：MoveMod、CmdData、ChessObj、ActionObj]<br/>
<br/>
　　了解InputCtrl如何使用後，就可以先進入基本的 角色移動 功能了。<br/>
<br/>
　　MoveMod這個類別主要的作用，是處理玩家對角色的直接操作，例如：移動、攻擊...等行為。<br/>
<br/>
　　先向InputCtrl註冊後，開始等待通知，<br/>
若傳過來的InputInfo是角色需要的操作，則回傳true(已取用，不傳給下一個Listener)；<br/>
若不是則回傳false(不取用，繼續通知下一個Listener)。<br/>
<br/>
　　完成取用操作後，先辨別該操作代表哪種CmdData，再將對象哪個或哪群角色、Input點擊的位置放入CmdData的args之中，<br/>
以可攜、可執行、可還原、可取消的資料，排入流程控制或由多人連線傳遞到其他玩家端執行。<br/>
<br/>
　　所以基本上也不希望在CmdData內做類似狀態+Update持續執行的功能。<br/>
<br/>
　　回到 角色移動 ，例如可撰寫一支CmdData_Move，Do(執行)時會從args中讀取 角色要到達的位置、需要經過的中轉點，<br/>
並將角色移動前的位置也放入args中，提供給Undo時使用。接著對角色進行呼叫 移動的ActionObj。<br/>
<br/>
　　不過假設此次操作是即時戰略類，也可以直接呼叫ChessObj內的移動函式，讓ChessObj自己更改角色位置坐標即可。<br/>
但如果是戰棋中的移動，那麼就必須用ActionObj的方式，再透過BoardObj與MapObj來達到更接近棋盤的功能了。<br/>
<br/>
<br/>
(------------------以下是戰棋類的做法--------------------)<br/>
<br/>
[TODO]<br/>
