http://blog.csdn.net/chris_linchen/article/details/46896495

emerge sys-devel/clang

git submodule update --init --recursive  
./build.py --clang-completer --system-libclang  
注　ycmd的编译指南没有加 --system-libclang,结果一直没法用,这几天都是白折腾,加了这个重编,搞定了