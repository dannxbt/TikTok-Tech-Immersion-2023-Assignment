FROM golang:1.23
WORKDIR /app
COPY . .
RUN sh ./build.sh
EXPOSE 8888
CMD ["./output/bootstrap.sh"]
