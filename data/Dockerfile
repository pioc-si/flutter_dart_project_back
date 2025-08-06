FROM dart:3.7.0-sdk

WORKDIR /app

ADD . /app/
RUN dart pub get
RUN dart pub global activate conduit 5.1.5

EXPOSE 6200

ENTRYPOINT [ "dart","pub","run","conduit:conduit","serve","--port","6200" ]
