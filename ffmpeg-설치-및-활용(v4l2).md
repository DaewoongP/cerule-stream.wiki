[ffmpeg 설치 및 간단한 명령어](https://m.blog.naver.com/PostView.nhn?blogId=chandong83&logNo=220851288433&proxyReferer=http%3A%2F%2Fwww.google.co.kr%2Furl%3Fsa%3Dt%26rct%3Dj%26q%3D%26esrc%3Ds%26source%3Dweb%26cd%3D1%26ved%3D0ahUKEwjkqfaQhpHcAhXVdt4KHW9lCxkQFgglMAA%26url%3Dhttp%253A%252F%252Fm.blog.naver.com%252Fchandong83%252F220851288433%26usg%3DAOvVaw2_QzkAzldLQy4elTkaUhRS)

[라즈베리파이3B ffmpeg 하드웨어 가속](http://nbspcrop.blogspot.com/2018/04/3b-ffmpeg.html)

[ffmpeg 하드웨어 가속화 플랫폼 별 정보](https://trac.ffmpeg.org/wiki/HWAccelIntro)

[v4l2의 간단한 정의와 설치법](http://www.rasplay.org/?p=6257)

[v4l2와 ffmpeg를 이용한 카메라 캡처](https://trac.ffmpeg.org/wiki/Capture/Webcam)

ffmpeg와 v4l2가 제대로 구동하는지 확인하였다면 아래 명령어로 동영상을 찍고 플레이어로 확인
ffmpeg -f v4l2 -framerate 30 -video_size 640x480 -i /dev/video0 output.mkv

오류 해결 방법 
[mmap : 디바이스 오류 해결방법](https://github.com/ccrisan/motioneye/issues/489)

