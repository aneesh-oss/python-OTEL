# Dockerfile
FROM python:3.7
COPY requirements.txt /frontendapp/requirements.txt
WORKDIR /frontendapp

RUN pip install -r requirements.txt
RUN pip install \
    opentelemetry-distro \
    opentelemetry-exporter-otlp \
    opentelemetry-instrumentation \
    opentelemetry-instrumentation-flask 
COPY . /frontendapp
# ENTRYPOINT ["opentelemetry-instrument", "--exporter_otlp_endpoint=http://otel-collector:4317", "--metrics_exporter=otlp", "--traces_exporter=otlp", "--service_name=frontend"]
ENTRYPOINT [ "opentelemetry-instrument" ]
CMD ["python", "run.py"]
# ENTRYPOINT ["python"]
# CMD ["run.py"]