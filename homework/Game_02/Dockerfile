FROM httpd:2.4

# git 설치
RUN apt-get update && apt-get install -y git

# 게임 클론 후 기존 htdocs 지우고 복사
RUN git clone https://github.com/divyanshusahu/Tennis-Game.git /tmp/game && \
    rm -rf /usr/local/apache2/htdocs/* && \
    cp -r /tmp/game/* /usr/local/apache2/htdocs/

EXPOSE 80
CMD ["httpd-foreground"]
