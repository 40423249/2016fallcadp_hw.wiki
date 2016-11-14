在 KMOL 相關課程中, Git 工具已經內建在可攜程式系統中, 只要啟動 start.bat, 就可以在對應的命令列中執行 Git 指令. 其中可攜 Git 工具下載自 https://git-scm.com/download/win.

課程的進行, Git 倉儲都是在 github.com 中建立, 然後再 git clone 到近端進行改版, 但是也可以直接在近端起始 Git 倉儲, 相關說明請參考 如何起始倉儲.

當使用者初次在 CADLAB 電腦輔助設計室使用可攜系統, 必須設定用戶的識別資料:

git config --global user.name "s學號"

git config --global user.email s學號@gm.nfu.edu.tw

設定後, .gitconfig 檔案會存放在 y:\home\ 目錄中, 使用者可以將完成設定的 .gitconfig 檔案存在自己的 USB 隨身碟或網路上, 以便備用.

另外, 若希望 Git 指令也使用系上的代理主機, 則可利用下列指令設定:

git config --global http.proxy http://proxy.mde.tw:3128

git config --global https.proxy http://proxy.mde.tw:3128

完成設定後, 代理主機資料也會存入 y:\home\.gitconfig 檔案中.

在計算機程式課程中, 每一個 Github 倉儲都必須設定名稱為 gh-pages 的分支, 因為這個特殊的分支, 可以直接利用流覽器檢視其 html 與 Javascript 資料內容. 至於與 Github 帳號對應的 "帳號.github.io" 倉儲, 則可以將網頁內容放在 master 分支, Github 會讓用戶直接利用 https://帳號.github.io 擷取這個倉儲的 html 與 Javascript 資料, 因此我們將這個倉儲稱為個人的帳號對應網頁倉儲, 或簡稱為個人的 Github 帳號網頁.

當使用者將某一個倉儲 git clone 到近端後, 可以利用 git branch 檢查目前所在的分支, 也可以利用 git checkout gh-pages 將工作目錄的內容, 切換到 gh-pages 分支. 也可以直接在 Github 伺服器中, 利用各倉儲的 settings, 設定倉儲的 default 分支.

另外一個與倉儲分支有關, 必須特別注意的是, 當使用者從近端將改版資料推送到遠端時, 除非要推送到 master 分支可以省略外, 若要推送到 gh-pages 分支, 必須明確指名.

利用 git push origin gh-pages 指令, 就是利用 git push 以原來 git clone repository_url 將資料下載到近端的 repository_url 用 origin 代替, 指名將改版資料推送到遠端原倉儲的 gh-pages 分支.

因為自 2016 Fall 開始, 要將各班的評分用倉儲全部設定為 gh-pages 分支, 且希望從課程倉儲中, 以 submodule 功能, 納入各分組的倉儲, 然後再由各分組以 submodule, 納入各組員的作業倉儲, 且各倉儲的 gh-pages 分支中都包含一組 reveal.js 與 pelican blog 的資料架構, 因此各修課班級的課程網頁就可以由上往下, 依據各評分階段的 submodule 版本對應, 取得各組與各學員的時間註記版本資料.

而當課程結束後, 任何人也都能夠利用 git 指令, clone 各課程倉儲的所有資料, 並且直接在近端用瀏覽器檢視內容. (只有影片資料位於 Vimeo 或 Youtube, 其餘資料都存在倉儲中)

當某一倉儲的管理者, 包含倉儲擁有者與協同者, 都可以將倉儲 git clone 到近端後, 利用 git submodule add 指令, 建立子模組.