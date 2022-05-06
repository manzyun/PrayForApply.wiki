# Development Process / 開発の進め方 

## 基本的な開発の流れ

1. [メンバー全員] 前回のSprint完了後、話し合って次Sprintのゴールを決める
2. [yoshino] Sprintのゴールに対するIsuueを発行する
3. [各メンバー] 割り振られたIssueに対する作業に着手、着手したら[プロジェクトボード](https://github.com/users/manzyun/projects/5/views/1)のissueの状態を「Todo」から「In Progressに移動する
   * 開発作業
     1. ソースを修正する作業はmainブランチをベースとして新規ブランチを作成し作業に当たる
     2. 対応コミットをpushしたら、mainブランチに対してPRする
   * 調査作業
      1. 調査した内容を逐次issueに記載する
      2. 何か開発作業に関する手順が明らかになった場合はWikiに開発ドキュメントとして記載する
4. [各メンバー] 各作業が完了したら、yoshinoにPR/確認依頼を行う
5. [yoshino] issueに対する対応が行えているかをチェックする、対応が行えていると判断した場合、マージする/問題ないことを伝える

## issueの流れ

### issue 作成

0. 問題の発生、課題・目標を定義
1. [Issuesページ](https://github.com/manzyun/PrayForApply/issues)で「New issue」ボタンを押下し、issue作成画面に遷移
2. 問題・課題の内容を記載して「Submit new issue」ボタンを押下、issue画面に遷移
3. 画面右側のissue設定を以下の通りに変更する
   * Assignees : 問題部分の担当者
   * Label : 現在のSprint (例、Sprint1, Sprint2)
   * Projects : Pray For Apply Milestones

### issue 作成後

#### 開発作業

1. [各メンバー] mainブランチをベースとして新規ブランチを作成し、作成した新規ブランチで開発作業を行う
2. [各メンバー] 対応が完了したら対応コミットをpushする。
3. [各メンバー] [Pull requestsページ](https://github.com/manzyun/PrayForApply/pulls)の「New pull request」ボタンを押下して、対象ブランチ指定画面に遷移
4. [各メンバー] baseにmain、compareに作業ブランチを指定して「Create pull request」ボタンを押下してpull request作成画面に遷移
5. [各メンバー] 問題・課題の内容を記載　(commentの方に #<対するissueの番号> を記載すること 例：#22)
6. [各メンバー] 右側の設定を以下の通りに設定する。
   * Reviewers : yoshino.ittetsu
   * Assignees : yoshino.ittetsu
   * Label : 現在のSprint (例、Sprint1, Sprint2)
   * Projects : Pray For Apply Milestones
7. [各メンバー] 「Create pull request」ボタンを押下
8. [yoshino] pull requestを確認し、問題がなければマージを行い、issueをCloseする

#### 調査作業

1. [各メンバー] issueに調査状況を逐次記載する。
2. [各メンバー] 調査が完了したら調査した結果をissueもしくはWikiに記載しyoshinoに確認依頼をする
3. [yoshino] 調査結果の内容を確認し、問題がなければその旨をメンバーに伝えてissueをCloseする

※ yoshinoの方で対応が困難と判断した場合は一旦、強制的にCloseするので逐次相談してください
