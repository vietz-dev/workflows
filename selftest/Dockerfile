FROM busybox:1.37
ARG MESSAGE=unset
RUN echo "$MESSAGE" > /message
USER 1000
CMD ["cat", "/message"]
