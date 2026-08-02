The fastest way is a **single-node Docker Compose** with 3 containers:

* Elasticsearch
* Kibana
* Logstash

### Directory

```text
elk/
├── docker-compose.yml
└── logstash/
    └── pipeline/
        └── logstash.conf
```

### docker-compose.yml

```yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:9.1.4
    container_name: elasticsearch
    environment:
      discovery.type: single-node
      xpack.security.enabled: "false"
      ES_JAVA_OPTS: "-Xms512m -Xmx512m"
    ports:
      - "9200:9200"
    volumes:
      - esdata:/usr/share/elasticsearch/data
    healthcheck:
      test:
        [
          "CMD-SHELL",
          "curl -fsS http://localhost:9200/_cluster/health || exit 1"
        ]
      interval: 10s
      timeout: 5s
      retries: 20
      start_period: 30s

  kibana:
    image: docker.elastic.co/kibana/kibana:9.1.4
    container_name: kibana
    depends_on:
      elasticsearch:
        condition: service_healthy
    environment:
      ELASTICSEARCH_HOSTS: "http://elasticsearch:9200"
    ports:
      - "5601:5601"

  logstash:
    image: docker.elastic.co/logstash/logstash:9.1.4
    container_name: logstash
    depends_on:
      elasticsearch:
        condition: service_healthy
    environment:
      LS_JAVA_OPTS: "-Xms256m -Xmx256m"
    ports:
      - "8080:8080"
    volumes:
      - ./logstash/pipeline:/usr/share/logstash/pipeline:ro

volumes:
  esdata:
```

### logstash/pipeline/logstash.conf

```conf
input {
  http {
    port => 8080
    codec => json
  }
}

output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "jobs"
  }

  stdout {
    codec => rubydebug
  }
}
```

### Start

```bash
docker compose up -d
```

### Verify

```bash
docker ps
```

Should show:

```text
elasticsearch
kibana
logstash
```

### Quick test: Logstash → Elasticsearch

Send a doc through Logstash's HTTP input:

```bash
curl -X POST http://localhost:8080/ \
  -H "Content-Type: application/json" \
  -d '{"title":"Staff Engineer","company":"Anthropic","salary":250000}'
```

Verify it landed in Elasticsearch:

```bash
curl "http://localhost:9200/jobs/_search?q=company:Anthropic&pretty"
```

A hit with your doc back confirms the full pipeline (HTTP → Logstash → ES) works.

### Open Kibana

```
http://localhost:5601
```

Then:

1. **Analytics → Discover**
2. Create a data view for `jobs`
3. You'll see your JSON document.

---

This gives you a working ELK stack in **5–10 minutes**.

Once it's running, the next logical step is to connect a small Python scraper that POSTs JSON to Logstash so you can watch documents flow into Elasticsearch in real time.


