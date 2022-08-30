# Windows

## 遠端桌面多開的方法

https://weirenxue.github.io/2021/06/13/rdp_windows_10_multi/

[RDPWrap](https://github.com/stascorp/rdpwrap/releases)

### 連線數量的問題? 

![image-20220119162404159](pic/Windows/image-20220119162404159.png)



http://blog.itpub.net/9252210/viewspace-590677/

增加连接数量，即设置可连接的数量多些默认情况下允许远程终端连接的数量是2个用户，我们可以根据需要适当增加远程连接同时在线的用户数。

单击`开始→运行`，输入`gpedit.msc`打开组策略编辑器窗口，依次定位到`计算机配置→管理模板→Windows 组件→遠程桌面服務→連接→限制連接的數量`，再双击右侧的“限制连接数量”，将其TS允许的最大连接数设置大一些即可。**記得要重新開機**

![image-20220119162519352](pic/Windows/image-20220119162519352.png)



## Windows7 安裝沒有USB3.0驅動的問題

https://ericchannet.wordpress.com/2021/04/16/install-windows-7-add-usb-driver/

https://ericchannet.wordpress.com/2022/03/15/download-windows-7-iso-with-usb30-driver-x64-cht-uefi-gpt-tutorial/

1 – 準備文件

在你的硬碟**C**建立一個名為 **temp** 的資料夾
在 **temp** 下建立五個資料夾，分別命名為 **src , mount , winremount , hotfix** 和 **drivers**

將 ISO 檔用 WinRAR 或 7-Zip 解壓至 **C:\temp\src** 到主機板官網，尋找你的主機板型號驅動程式。Eric 在此用 MSI B450 Gaming Plus Max 做例子。下載 Chipset Driver，更重要是 USB Driver

![img](pic/Windows/msi-b450-driver.png)

解壓縮文件，花一些時間找找 Hotfix 之類的文件，可能是 “.msu" 或 “.cab" 檔案，複製到 C:\temp\hotfix

將 USB 驅動程式檔案複製到 C:\temp\drivers

2 – 使用CMD DISM

用管理員身份打開 cmd.exe，然後輸入以下文字， 每段文字都是一行不分開 (當然是複製文字比較快)

```
dism /Mount-Image /ImageFile:c:\temp\src\sources\boot.wim /Index:1 /MountDir:c:\temp\mount

dism /Image:C:\temp\mount /Add-Package /PackagePath:c:\temp\hotfix

dism /Image:C:\temp\mount /Add-Driver /Driver:c:\temp\drivers /Recurse

dism /Unmount-Image /MountDir:C:\temp\mount /Commit

dism /Mount-Image /ImageFile:c:\temp\src\sources\boot.wim /Index:2 /MountDir:c:\temp\mount

dism /Image:C:\temp\mount /Add-Package /PackagePath:c:\temp\hotfix

dism /Image:C:\temp\mount /Add-Driver /Driver:c:\temp\drivers /Recurse

```

將 C:\temp\mount\sources 下的全部內容，複製並覆蓋到 C:\temp\src\sources，然後執行下列 DISM 指令

```
dism /Unmount-Image /MountDir:C:\temp\mount /commit
```

執行下列指令以取得 Install.wim 檔案中的索引，
然後檢查每個索引，以確定必須更新的索引數

```
dism /Get-WimInfo /WimFile:c:\temp\src\sources\install.wim
```

以下例子是4個，每段文字都是一行不分開

```bat
dism /Mount-Image /ImageFile:c:\temp\src\sources\install.wim /Index:1 /MountDir:c:\temp\mount

dism /Image:C:\temp\mount /Add-Package /PackagePath:c:\temp\hotfix

dism /Image:C:\temp\mount /Add-Driver /Driver:c:\temp\drivers /Recurse

dism /Mount-Image /ImageFile:c:\temp\mount\windows\system32\recovery\winre.wim /Index:1 /MountDir:c:\temp\winremount

dism /Image:C:\temp\winremount /Add-Package /PackagePath:c:\temp\hotfix

dism /Image:C:\temp\winremount /Add-Driver /Driver:c:\temp\drivers /Recurse

dism /Unmount-Wim /MountDir:C:\temp\winremount /Commit

dism /Unmount-Wim /MountDir:C:\temp\mount /Commit

............ 下面是索引 2 ............

dism /Mount-Image /ImageFile:c:\temp\src\sources\install.wim /Index:2 /MountDir:c:\temp\mount

dism /Image:C:\temp\mount /Add-Package /PackagePath:c:\temp\hotfix

dism /Image:C:\temp\mount /Add-Driver /Driver:c:\temp\drivers /Recurse

dism /Mount-Image /ImageFile:c:\temp\mount\windows\system32\recovery\winre.wim /Index:1 /MountDir:c:\temp\winremount

dism /Image:C:\temp\winremount /Add-Package /PackagePath:c:\temp\hotfix

dism /Image:C:\temp\winremount /Add-Driver /Driver:c:\temp\drivers /Recurse

dism /Unmount-Wim /MountDir:C:\temp\winremount /Commit

dism /Unmount-Wim /MountDir:C:\temp\mount /Commit

............ 下面是索引 3 ............

dism /Mount-Image /ImageFile:c:\temp\src\sources\install.wim /Index:3 /MountDir:c:\temp\mount

dism /Image:C:\temp\mount /Add-Package /PackagePath:c:\temp\hotfix

dism /Image:C:\temp\mount /Add-Driver /Driver:c:\temp\drivers /Recurse

dism /Mount-Image /ImageFile:c:\temp\mount\windows\system32\recovery\winre.wim /Index:1 /MountDir:c:\temp\winremount

dism /Image:C:\temp\winremount /Add-Package /PackagePath:c:\temp\hotfix

dism /Image:C:\temp\winremount /Add-Driver /Driver:c:\temp\drivers /Recurse

dism /Unmount-Wim /MountDir:C:\temp\winremount /Commit

dism /Unmount-Wim /MountDir:C:\temp\mount /Commit

............ 下面是索引 4 ............

dism /Mount-Image /ImageFile:c:\temp\src\sources\install.wim /Index:4 /MountDir:c:\temp\mount

dism /Image:C:\temp\mount /Add-Package /PackagePath:c:\temp\hotfix

dism /Image:C:\temp\mount /Add-Driver /Driver:c:\temp\drivers /Recurse

dism /Mount-Image /ImageFile:c:\temp\mount\windows\system32\recovery\winre.wim /Index:1 /MountDir:c:\temp\winremount

dism /Image:C:\temp\winremount /Add-Package /PackagePath:c:\temp\hotfix

dism /Image:C:\temp\winremount /Add-Driver /Driver:c:\temp\drivers /Recurse

dism /Unmount-Wim /MountDir:C:\temp\winremount /Commit

dism /Unmount-Wim /MountDir:C:\temp\mount /Commit

............ 下面是索引 5 ............

dism /Mount-Image /ImageFile:c:\temp\src\sources\install.wim /Index:5 /MountDir:c:\temp\mount

dism /Image:C:\temp\mount /Add-Package /PackagePath:c:\temp\hotfix

dism /Image:C:\temp\mount /Add-Driver /Driver:c:\temp\drivers /Recurse

dism /Mount-Image /ImageFile:c:\temp\mount\windows\system32\recovery\winre.wim /Index:1 /MountDir:c:\temp\winremount

dism /Image:C:\temp\winremount /Add-Package /PackagePath:c:\temp\hotfix

dism /Image:C:\temp\winremount /Add-Driver /Driver:c:\temp\drivers /Recurse

dism /Unmount-Wim /MountDir:C:\temp\winremount /Commit

dism /Unmount-Wim /MountDir:C:\temp\mount /Commit



```

3 – 不要關閉CMD，在網上下載 oscdimg

[載點](https://answers.microsoft.com/en-us/windows/forum/windows_7-windows_install/where-is-oscdimgexe/b6ccd22e-b478-4222-b370-d5aaf021f575)，把 oscdimg.exe 放在 C:\Windows\System32

然後繼續CMD工作，建立新ISO檔

UEFI模式可以讓你安裝在GPT硬碟中，並且是用UEFI啟動的

選擇一：適用於 Legacy BIOS 開機模式：

```
oscdimg -LTEST -m -u2 -bC:\temp\src\boot\etfsboot.com C:\temp\src C:\temp\Win7.NVME.ISO
```

選擇二： 適用於 Legacy 和 UEFI BIOS 多重開機模式：

```
oscdimg -LTEST -m -u2 -bootdata:2#p0,e,bC:\temp\src\boot\etfsboot.com#pEF,e,bC:\temp\src\efi\microsoft\boot\efisys.bin C:\temp\src C:\temp\Win7.NVME.ISO
```

使用 ISO 檔建立可開機的 USB（FAT32 格式）或可開機的 DVD

如果 ISO 檔的大小超過 4.7 GB，請使用雙層 DVD 或藍光光碟來燒錄 ISO 檔

如果是 UEFI 開機（僅適用於 64 位元版本的 Windows 7 作業系統或更高版本），請檢查 USB 快閃記憶體隨身碟的 EFI\BOOT\ 下是否有 BOOTX64.EFI 檔案。如果沒有，請執行下列動作：

1. 將 bootmgfw.efi 檔案從 C:\Windows\Boot\EFI 複製到 USB 快閃記憶體隨身碟的 EFI\BOOT\ 中
2. 將檔案重新命名為 BOOTX64.EFI

4 – 安裝

Eric在此將ISO檔燒錄在光碟內，開機時按下F11 (以MSI主機板為例)，選擇有UEFI字樣的光機，就成功進入安裝畫面

要注意，剛才Eric加入的是 USB 3.1 Driver，所以我的 MSI B450 主機板，只有兩個3.1插頭可用，另外的 USB 3.0 和 2.0 沒反應，是正常的

5 – 建議

安裝 [KB3138612](https://www.microsoft.com/zh-TW/download/details.aspx?id=51212)、[KB3004394](https://www.microsoft.com/zh-tw/download/details.aspx?id=45633) 及 [WUFUC](https://github.com/zeffy/wufuc/releases)（WUFUC 用來關閉"不支援的硬件"提示），否則系統更新器無法正常運作

## 停用串口滑鼠

1. win + R 執行 `regedit`

   ![image-20220720100909256](pic/Windows/image-20220720100909256.png)

2. 前往路徑 `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\sermouse`

   ![image-20220720101029227](pic/Windows/image-20220720101029227.png)

3. 將名為`Start`的機碼由`3`改成`4`

4. ![image-20220720101152649](pic/Windows/image-20220720101152649.png)

5. 重開機

https://forums.radioreference.com/threads/headache-saver-disable-microsoft-serial-mouse-detection.438104/

