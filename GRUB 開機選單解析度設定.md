GRUB 開機選單解析度設定

1. 開機進入 Linux 任何一個發行版並進入 GRUB 資料夾

路徑：
/etc/default/grub


2. 開啟 GRUB 文件並編輯解析度參數

檔案位置：
/etc/default/grub

參數：
GRUB_GFXMODE

請依照需求設定解析度

3. 更新 GRUB 

指令：
sudo update-grub

最後重新開機