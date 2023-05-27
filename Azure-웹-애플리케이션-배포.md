test로는 많이 해봤지만, 실제로 어느정도의 crud 기능이 구현된 서비스를 배포해보는것은 처음이였다.

해결 했어야 하는 이슈는 db 문제.

계속 안되던 문제를 해결한 방법은


기존 db를 삭제.

ALLOWED_HOST에 호스트네임 추가

타임존 설정



requiremnets 파일 생성하고 whitenoises, psycopg2, gunicorn 설치 등 새로 배운게 많았다.
