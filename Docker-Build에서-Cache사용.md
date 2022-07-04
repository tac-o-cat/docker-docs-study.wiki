COPY ["package.json", "package-lock.json*", "./"]

전체를 복사하기 전에 두 파일만 먼저 복사하고 nodemodules을 설치하면 docker build의 cache를 잘 사용할 수 있다. 