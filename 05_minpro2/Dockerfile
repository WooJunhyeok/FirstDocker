FROM quay.io/centos/centos:9

RUN yum -y install httpd php \
    && yum clean all

VOLUME /var/www/html /var/log/httpd
ADD src.tar /var/www/html

EXPOSE 80

ENTRYPOINT ["/usr/sbin/httpd", "-D", "FOREGROUND", "-f", "/etc/httpd/conf/httpd.conf"]
