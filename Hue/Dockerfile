FROM gethue/hue:20260611-140101

# due to problems in lab MI A2-1
RUN /usr/share/hue/build/env/bin/pip uninstall -y polars && \
    /usr/share/hue/build/env/bin/pip install polars-lts-cpu

COPY ./config/ /usr/share/hue/desktop/conf/
