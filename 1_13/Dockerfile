# use here COPY 1_13 .
FROM golang:1.16

WORKDIR /usr/src/app

COPY 1_13 .
<<<<<<< HEAD
=======

ENV REQUEST_ORIGIN=http://localhost:5001
>>>>>>> b209d09080f106bb9af3b2ea96f6fd9374cdffdc

RUN go build

EXPOSE 8080

CMD ["./server"]
