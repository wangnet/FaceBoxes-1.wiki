1===========================================
https://github.com/zeusees/FaceBoxes
编译过程
问题1 https://www.cnblogs.com/chinesezyc/p/6945966.html
修改makefile407行
#COMMON_FLAGS += $(foreach includedir,$(INCLUDE_DIRS),-isystem $(includedir))

COMMON_FLAGS += $(foreach includedir,$(INCLUDE_DIRS),-I $(includedir))


2===========================================
xiaomi_faceboxs/FaceBoxes$ sudo make pycaffe
CXX/LD -o python/caffe/_caffe.so python/caffe/_caffe.cpp
python/caffe/_caffe.cpp:10:31: fatal error: numpy/arrayobject.h: No such file or directory
compilation terminated.
Makefile:502: recipe for target 'python/caffe/_caffe.so' failed
make: *** [python/caffe/_caffe.so] Error 1
(python3) ai@ai:~/big_disk/GearRoundSpace/face_detection/xiaomi_faceboxs/FaceBoxes$

https://github.com/BVLC/caffe/issues/1284

used python2.7 sudo to make
sudo pip uninstall numpy
sudo pip install numpy
make clean
make pycaffe 
