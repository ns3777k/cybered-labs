FROM debian:trixie-slim@sha256:28de0877c2189802884ccd20f15ee41c203573bd87bb6b883f5f46362d24c5c2

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update -y && \
    apt-get upgrade -y && \
    apt-get install -y nginx procps && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/* && \
    rm -rf /var/www/* && \
    mkdir -p /var/www/eazy-dev.ru/img && \
    useradd nikita && \
    groupadd safonov && \
    usermod -aG safonov nikita

COPY ./index.html /var/www/eazy-dev.ru/
COPY ./img.jpg /var/www/eazy-dev.ru/img/

RUN chmod -R 754 /var/www/eazy-dev.ru && \
    chown -R nikita:safonov /var/www/eazy-dev.ru && \
    sed -i 's/\/var\/www\/html/\/var\/www\/eazy-dev.ru/g' /etc/nginx/sites-enabled/default && \
    sed -i 's/www-data/nikita/g' /etc/nginx/nginx.conf

CMD ["nginx", "-g", "daemon off;"]