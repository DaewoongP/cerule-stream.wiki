#V4L2의 설명

**V4L2란 리눅스에서 카메라 입력을 받기위한 표준 인터페이스로서** V4L2를 설치 후 활성화 시에 사용자 프로그램이 커널을 통해 I/O요청을 확인하고 장치 드라이버로 전송이 이루어지는 것이 가능해진다.
이러한 것처럼 사용자 프로그램이 커널을 통해 시스템 하드웨어에 접근 할 수 있도록 “dev” 디렉토리 내에 “video*” 라는 장치 파일이 생성이 이루어진다. **사용자는 이러한 “/dev/video*”을 통해 자료를 읽거나 기타 장치로 자료를 전송이 가능해진다.**

**V4L2(Video4Linux2)가 지원하는 소프트웨어는 아래와 같다.**

•aMSN

•DVswitch

•Ekiga

•FFMpeg

•FreeJ

•GStreamer

•kdetv

•Kopete

•LiVES

•MPlayer

•MythTV

•OpenCV

•PyGame

•Skype

•tvtime

•VLC media player

•xawtv

•Zoneminder


##UV4L2 드라이브 설치
**2014년 01월 07일 을 기준으로 라즈베리파이 재단에서 V4L2 드라이브를 펌웨어에 기본 탑재 되었다.**
**단, 기본 장치드라이브만 커널 모듈에 포함이 되었을 뿐, uv4l 기능 활용을 위해선 어플리케이션 사용을 위해선 기존과 같이 소스리스트를 등록 해 주여야 만 한다.**

1.**전용 카메라 장치 활성화**

config 접속
```
sudo raspi-config
```
![](https://i1.wp.com/www.rasplay.org/wp-content/uploads/cam_1.jpg)
![](https://i0.wp.com/www.rasplay.org/wp-content/uploads/cam_2.jpg)
![](https://i0.wp.com/www.rasplay.org/wp-content/uploads/cam_3.jpg)
![](https://i0.wp.com/www.rasplay.org/wp-content/uploads/cam_4.jpg)
2.v4l2 드라이버 활성화
```
$ sudo modprobe bcm2835-v4l2

pi@openmake ~ $ ls /dev/video0
/dev/video0
```

3. v4l2 인증키 설치


