**FFMPEG의 설명**

FFmpeg은 디지털 음성 스트림과 영상 스트림에 대해서 다양한 종류의 형태로 기록하고 변환하는 컴퓨터 프로그램이다. FFmpeg은 명령어를 직접 입력하는 방식으로 동작하며 여러가지 자유 소프트웨어와 오픈 소스 라이브러리로 구성되어 있다. 라이브러리 중에는 libavcodec도 들어있는데, 이 라이브러리는 음성/영상 코덱 라이브러리로 여러 프로젝트에서 쓰이고 있다.

** 설치 방법**

1.**빌드 패키지 설치**
```
$ sudo apt install git build-essential
```

2.**H264 소스 다운로드, 컴파일**
```
$  cd ~/workspace.ffmpeg
$  git clone git://git.videolan.org/x264
$  cd x264
$  ./configure --enable-static
$  make
$  sudo make install
$ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
```
3.**FFMPEG 설치**
```
$  cd ~/workspace.ffmpeg
$  git clone git://source.ffmpeg.org/ffmpeg.git ffmpeg
$  cd ffmpeg
$  ./configure --prefix=/opt/ffmpeg --arch=armel --target-os=linux --enable-gpl --enable-nonfree --enable-libmp3lame --enable-libfaac --enable-libx264 --enable-version3 --disable-mmx
$  make
$  sudo make install
$  export PATH=$PATH:/opt/ffmpeg/bin
```

4.**설치 확인**
```
$ ffmpeg -version
```

5.**이미지 추출**
```
$ ffmpeg -f video4linux2 -i /dev/video0 -r 10 -f image2 camera%03d.jpg
```

6.**flv 포맷으로 동영상 저장**
```
ffmpeg -f video4linux2 -i /dev/video0 -f flv out.flv
```

**7.하드웨어 가속화**





