## 設計原因
<br/>
　　如果要在unity中達到:<br/>
　　1.開局時:畫面淡入->鏡頭巡覽場景->鏡頭放到初始位置->依序擺放棋子->回合動畫->開始戰鬥<br/>
　　2.戰鬥後:停止戰局運作->出現失敗畫面->淡出<br/>
　　...之類的。<br/>
<br/>
　　在原本的清況下，應該會在上一階段的script中呼叫下一階段script中的enable、disable各種方式。<br/>
但這樣一來會讓script之間過於不通用，每一個切換要寫的內容都不一樣，如果要插入或刪除一個階段就會變得比較麻煩。<br/>
<br/>
　　或者寫一段控制狀態機的script，在每個狀態的開始、執行、結束執行特定內容，<br/>
不過為了因應各種需求，狀態機的script就會變得越來越複雜，也不容易維護。<br/>
<br/>
　　所以為了解決這個問題，我用狀態機的概念做了一些修改，讓流程可以更容易被編輯、增修。<br/>
<br/>
## 概念
### ProcessNode 節點
(相當於狀態機的 狀態)<br/>
<br/>
一個 Node 相當於容器，包含一個或多個 Event、Condition，以及指向下一個或多個 Node 的nextNodeList變數。<br/>
### ProcessEvent 事件
(相當於狀態機的 執行內容)<br/>
一個 Event 包含 Begin()、End() 兩個函式介面。<br/>
### ProcessCondition 條件 
(相當於狀態機的 切換條件)<br/>
一個 condition 簡單來說，也包含Begin()、End()兩個函式，以及isCompelete這個變數。<br/>
<br/>
## 運作流程
執行起來會是這樣：<br/>
1.  呼叫某 Node.Begin() 進入此 Node，<br/>
2.  Node 依序呼叫自己包含的 每一個Event.Begin()，執行 Event 中的內容。<br/>
3.  Node 依序呼叫自己包含的 每一個Condition.Begin()，開始進行 Condition 的偵聽。<br/>
4.  Condition 在偵聽到條件內容滿足時，將自己的isCompelete設為ture。
5.  當 Node 偵聽到所有的 Condition.isCompelete 為 true 時，<br/>
6.  Node 呼叫 nextNodeList中 每一個Node.Begin()，進入下一個或多個 Node。<br/>
7.  Node 呼叫自己的End()，也就是呼叫自己包含的 每一個Event.End() 、 每一個 Condition.End()。<br/>
8.  關閉 該Node ，直到有人再次呼叫他的 Begin()後再次執行 步驟 1.。<br/>
<br/>
<br/>
<br/>
<br/>
## TODO:
Node應該依照需求衍生更多子類別，<br/>
例如：<br/>
1.複雜條件式(目前條件的判定只有簡單條件式)，<br/>
2.自啟動、自關閉、不關閉等特性(目前還只是用勾選變數判斷)。<br/>
3.執行流程或許應該參考nodejs的async？<br/>
　　　　