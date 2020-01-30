## **1. Branch**
- `Git branch "Tên branch" ` : Tạo branch mới với tên (Vẫn đứng ở branch cũ).
- `Git checkout "Tên branch" ` : Switch qua branch "Tên".
- `Git branch` : List các branch đang ở local có.
- `Git checkout "Tên branch" -b` : Tạo và checkout branch mới.
- `Git push --set-upstream origin "Tên branch" ` : push code lên branch chưa có trên remote.

## **2. Merge** : checkout về lại branch master (or branch muốn merge code vào)
- `Git merge "Tên branch" ` : merge code branch "Tên" -> branch đang đứng.

## **3. Git Rebase branch_A** : Merge code (cả các commit) branch A vào branch đang đứng.
- Branch Fix:  `----fix_1-----fix_2` (Branch đang đứng)
- Branch Dev:  `----dev_1-----dev_2`
- ==>  Git rebase dev:  Branch Fix==> `-----dev1-----dev2------fix1-----fix2   `

## **4. Git Reset 
- `git reset --hard HEAD`: Reset all uncommited code
- `git reset --hard commit_id` : reset code về vị trí commit_id

## **5. Git stash: Lưu thay đổi hiện tại đang code nhưng ko phải commit 
- `Git stash list` => Show list cái stash (`git stash` = `git stash push`)
- `Git stash apply stash@{x}`: update code ở stash id x vào code hiện tại

## **5. Git push: 
- `git push -f origin _branchname_` : Ghi đè local branch lên remote
- `git push --force-with-lease origin _branchname_` : Ghi đề nếu code ở local same value so với origin, Không ghi đề nếu code ở local doesn't same value ở origin (code do trong team up...)  

## **6. Pull Request** : 
- Tạo yêu cầu merge code vào branch nào đó, cho phép comment vào code....
