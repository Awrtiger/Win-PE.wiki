### 不需要装任何软件，用Windows自带命令进行修改。

1. 首先需要建立个文件夹，比如`C:\path\mount`，而`.WIN文件`路径为`C:\path\WEPE64.WIM`。

2. 用管理员模式运行`cmd`（windows powershell也可），然后输入`Dism /mount-wim /wimfile:C:\path\WEPE64.WIM /index:1 /MountDir:C:\path\mount` 进行挂载。

3. 进入`C:\path\mount`文件夹查看是否挂载成功。

4. `Program Files`文件夹可以进行添加删除软件，文件夹下的`PETools.ini文件`可进行一些桌面快捷等修改。（其他文件修改自行琢磨）

5. 修改完成后，**关闭`C:\path\mount`文件夹的资源管理器界面以及里面的打开的文件**，然后进行卸载。

6. 用管理员模式运行`cmd`（windows powershell也可），然后输入`Dism /unmount-wim /MountDir:C:\path\mount /commit` 进行卸载。

7. 之后替换原有文件，[如何替换原版的WIM镜像](https://github.com/Awrtiger/Win-PE/wiki/%E5%A6%82%E4%BD%95%E6%9B%BF%E6%8D%A2%E5%8E%9F%E7%89%88%E7%9A%84WIM%E9%95%9C%E5%83%8F)。