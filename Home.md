## **1. Branch**
- `Git branch "Tên branch" ` : Tạo branch mới với tên (Vẫn đứng ở branch cũ).
- `Git checkout "Tên branch" ` : Switch qua branch "Tên".
- `Git branch` : List các branch đang ở local có.
- `Git checkout "Tên branch" -b` : Tạo và checkout branch mới.
- `Git push --set-upstream origin "Tên branch" ` : push code lên branch chưa có trên remote.

## **2. Merge** : checkout về lại branch master (or branch muốn merge code vào)
- `Git merge "Tên branch" ` : merge code branch "Tên" -> branch đang đứng.

## **3. Pull Request** : Tạo yêu cầu merge code vào branch nào đó, cho phép comment vào code....
