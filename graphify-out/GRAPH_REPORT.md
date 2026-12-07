# Graph Report - multi-org-rag  (2026-11-15)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 1005 nodes · 1252 edges · 29 communities (28 shown, 1 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `ef430cdc`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27

## God Nodes (most connected - your core abstractions)
1. `environment` - 45 edges
2. `environment` - 45 edges
3. `environment` - 45 edges
4. `data` - 34 edges
5. `environment` - 18 edges
6. `environment` - 18 edges
7. `environment` - 18 edges
8. `services` - 15 edges
9. `data` - 15 edges
10. `resources` - 12 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (29 total, 1 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.06
Nodes (62): PersistentVolumeClaim postgres-data, PersistentVolumeClaim backups, PersistentVolumeClaim vllm-chat-cache, PersistentVolumeClaim vllm-embeddings-cache, PersistentVolumeClaim vllm-reranker-cache, PersistentVolumeClaim openwebui-gwf-data, PersistentVolumeClaim openwebui-inge-graessle-data, PersistentVolumeClaim openwebui-ask-data (+54 more)

### Community 1 - "Community 1"
Cohesion: 0.07
Nodes (48): GENERIC_TIMEZONE, N8N_BASIC_AUTH_ACTIVE, N8N_BASIC_AUTH_PASSWORD, N8N_BASIC_AUTH_USER, N8N_EDITOR_BASE_URL, N8N_ENCRYPTION_KEY, N8N_HOST, N8N_METRICS (+40 more)

### Community 2 - "Community 2"
Cohesion: 0.12
Nodes (47): CHUNK_OVERLAP, CHUNK_SIZE, CONTENT_EXTRACTION_ENGINE, DATABASE_URL, DEFAULT_LOCALE, DEFAULT_MODEL_PARAMS, DEFAULT_MODELS, DEFAULT_USER_ROLE (+39 more)

### Community 3 - "Community 3"
Cohesion: 0.05
Nodes (46): args, env, image, name, ports, readinessProbe, resources, startupProbe (+38 more)

### Community 4 - "Community 4"
Cohesion: 0.05
Nodes (46): args, env, image, name, ports, readinessProbe, resources, startupProbe (+38 more)

### Community 5 - "Community 5"
Cohesion: 0.05
Nodes (46): args, env, image, name, ports, readinessProbe, resources, startupProbe (+38 more)

### Community 6 - "Community 6"
Cohesion: 0.06
Nodes (42): resources, HF_TOKEN, NVIDIA_VISIBLE_DEVICES, interval, retries, start_period, test, timeout (+34 more)

### Community 7 - "Community 7"
Cohesion: 0.05
Nodes (41): env, envFrom, image, name, ports, resources, volumeMounts, apiVersion (+33 more)

### Community 8 - "Community 8"
Cohesion: 0.05
Nodes (41): env, envFrom, image, name, ports, resources, volumeMounts, apiVersion (+33 more)

### Community 9 - "Community 9"
Cohesion: 0.05
Nodes (41): env, envFrom, image, name, ports, resources, volumeMounts, apiVersion (+33 more)

### Community 10 - "Community 10"
Cohesion: 0.05
Nodes (41): build, depends_on, environment, networks, restart, entrypoint, environment, image (+33 more)

### Community 11 - "Community 11"
Cohesion: 0.05
Nodes (40): env, image, livenessProbe, name, ports, readinessProbe, resources, volumeMounts (+32 more)

### Community 12 - "Community 12"
Cohesion: 0.06
Nodes (39): apiVersion, data, kind, metadata, apiVersion, data, kind, metadata (+31 more)

### Community 13 - "Community 13"
Cohesion: 0.06
Nodes (39): env, envFrom, image, name, ports, resources, volumeMounts, apiVersion (+31 more)

### Community 14 - "Community 14"
Cohesion: 0.06
Nodes (39): env, envFrom, image, name, ports, resources, volumeMounts, apiVersion (+31 more)

### Community 15 - "Community 15"
Cohesion: 0.06
Nodes (39): env, envFrom, image, name, ports, resources, volumeMounts, apiVersion (+31 more)

### Community 16 - "Community 16"
Cohesion: 0.06
Nodes (37): env, image, name, ports, readinessProbe, resources, volumeMounts, apiVersion (+29 more)

### Community 17 - "Community 17"
Cohesion: 0.06
Nodes (36): env, image, name, ports, readinessProbe, resources, apiVersion, kind (+28 more)

### Community 18 - "Community 18"
Cohesion: 0.06
Nodes (34): data, CHUNK_OVERLAP, CHUNK_SIZE, CONTENT_EXTRACTION_ENGINE, DEFAULT_LOCALE, DEFAULT_MODEL_PARAMS, DEFAULT_USER_ROLE, ENABLE_API_KEYS (+26 more)

### Community 19 - "Community 19"
Cohesion: 0.08
Nodes (32): depends_on, postgres, tika, driver, options, depends_on, image, logging (+24 more)

### Community 20 - "Community 20"
Cohesion: 0.07
Nodes (31): image, name, ports, readinessProbe, resources, apiVersion, kind, metadata (+23 more)

### Community 21 - "Community 21"
Cohesion: 0.09
Nodes (24): dependencies, express@^4.21.2, pg@^8.13.3, main, name, private, scripts, start (+16 more)

### Community 22 - "Community 22"
Cohesion: 0.09
Nodes (22): apiVersion, configMapGenerator, files, name, generatorOptions, disableNameSuffixHash, kind, namespace (+14 more)

### Community 23 - "Community 23"
Cohesion: 0.10
Nodes (20): nginx.ingress.kubernetes.io/proxy-body-size, nginx.ingress.kubernetes.io/proxy-buffering, nginx.ingress.kubernetes.io/proxy-http-version, nginx.ingress.kubernetes.io/proxy-read-timeout, nginx.ingress.kubernetes.io/proxy-send-timeout, apiVersion, paths, kind (+12 more)

### Community 24 - "Community 24"
Cohesion: 0.10
Nodes (19): apiVersion, spec, kind, metadata, name, namespace, spec, backoffLimit (+11 more)

### Community 25 - "Community 25"
Cohesion: 0.14
Nodes (13): driver, networks, backend, volumes, backups, n8n_ask_data, n8n_gwf_data, n8n_inge_graessle_data (+5 more)

### Community 26 - "Community 26"
Cohesion: 0.25
Nodes (7): apiVersion, data, init-multi-db.sql, kind, metadata, name, namespace

### Community 27 - "Community 27"
Cohesion: 0.29
Nodes (6): apiVersion, kind, app.kubernetes.io/part-of, metadata, labels, name

## Knowledge Gaps
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `services` connect `Community 1` to `Community 25`, `Community 10`, `Community 19`, `Community 6`?**
  _High betweenness centrality (0.036) - this node is a cross-community bridge._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.05734767025089606 - nodes in this community are weakly interconnected._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.07180851063829788 - nodes in this community are weakly interconnected._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.12210915818686402 - nodes in this community are weakly interconnected._
- **Should `Community 3` be split into smaller, more focused modules?**
  _Cohesion score 0.04625346901017576 - nodes in this community are weakly interconnected._
- **Should `Community 4` be split into smaller, more focused modules?**
  _Cohesion score 0.04625346901017576 - nodes in this community are weakly interconnected._
- **Should `Community 5` be split into smaller, more focused modules?**
  _Cohesion score 0.04625346901017576 - nodes in this community are weakly interconnected._