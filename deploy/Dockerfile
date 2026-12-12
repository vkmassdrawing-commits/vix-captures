# Static site image for Vix Draws World
FROM nginx:1.27-alpine

# Copy ONLY the files that are actually served (keeps image small & fast)
COPY index.html /usr/share/nginx/html/index.html
COPY thank-you.html /usr/share/nginx/html/thank-you.html
COPY assets /usr/share/nginx/html/assets

# Cache headers, gzip, long-lived static assets
COPY deploy/nginx-app.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
