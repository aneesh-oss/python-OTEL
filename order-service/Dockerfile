# Dockerfile
FROM python:3.7
COPY requirements.txt /orderapp/requirements.txt
WORKDIR /orderapp
RUN pip install -r requirements.txt
RUN pip install \
    opentelemetry-distro \
    opentelemetry-exporter-otlp \
    opentelemetry-instrumentation \
    opentelemetry-instrumentation-flask 
COPY . /orderapp
# ENTRYPOINT ["opentelemetry-instrument", "--exporter_otlp_endpoint=http://otel-collector:4317", "--metrics_exporter=otlp", "--traces_exporter=otlp", "--service_name=order-api"]
ENTRYPOINT [ "opentelemetry-instrument" ]
CMD ["python", "run.py"]
# ENTRYPOINT ["python"]
# CMD ["run.py"]