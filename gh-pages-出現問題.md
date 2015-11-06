因為在 f1cb538 提交時, 在倉儲中建立了一個與倉儲名稱相同的 2015fallcpb 目錄, 導致 github 視為 submodule, 而此一 submodule 卻沒有 initialize, 所以 gh-pages 建立時判定資料內容錯誤而停止 gh-pages 網頁的更新.

透過 git clone 倉儲

cd 倉儲

git rm -r 2015fallcpb

將此目錄刪除後, 再

git add -A

git commit -m "remove submodule"

git push origin gh-pages 

之後, gh-pages 的更新終於恢復正常.