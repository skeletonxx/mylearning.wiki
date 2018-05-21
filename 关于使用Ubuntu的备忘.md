&copy;
AT&T
>This is an H1
==============
this is an h2
-------------
1. 启用root权限：sudo passwd root
2. 设置googlepinyin输入法：
sudo apt-get install fcitx-googlepinyin  
在settings->Language Support里将keyboard input method system设置为fcitx  
重启  
在settings->Text Entry里，添加输入源，搜索google-pinyin添加即可
3. 安装opencv：https://docs.opencv.org/master/d7/d9f/tutorial_linux_install.html
4. 在anaconda中安装opencv：conda install -c conda-forge opencv
5. 安装opengl：
sudo apt-get install libglu1-mesa-dev  
sudo apt-get install libglut-dev  
sudo apt-get install freeglut3-dev
6. 安装完库及时更新：sudo ldconfig
7. cmake -DINSTALL_CREATE_DISTRIB=ON  
laravel diagnose 莫名其妙
composer config secure-http false

