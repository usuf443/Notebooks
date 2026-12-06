FROM nginx:stable-alpine

ENV PORT=10000

COPY index.html /usr/share/nginx/html/index.html
COPY images/ /usr/share/nginx/html/images/
COPY nginx.conf.template /etc/nginx/templates/default.conf.template

EXPOSE 10000
