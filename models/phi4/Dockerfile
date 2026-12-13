FROM hub.dataloop.ai/dtlpy-runner-images/cpu:python3.12_opencv

RUN apt-get update && \
    apt-get install -y --no-install-recommends zstd && \
    apt-get clean && rm -rf /var/lib/apt/lists/* && \
    curl -fsSLk https://ollama.com/install.sh | sed 's/curl -/curl -k -/g' | sh && \
    ollama --version

ENV PATH="/usr/local/bin:${PATH}"

# Pre-pull models at build time so the container starts instantly.
# Ollama sizes its compute threads to the node (96 on a 192-CPU node), far above
# the pod's CPU limit, so the threads are throttled and prompt processing crawls.
# Pin num_thread to the CPU limit of the service's podType (highmem-m = 6 CPUs);
# keep NUM_THREAD in sync if the podType in dataloop.json changes.
# Without a GPU Ollama defaults to a 4096-token context and truncates longer
# prompts from the front, dropping the system prompt and tool definitions.
ARG NUM_THREAD=6
ARG NUM_CTX=16384
RUN ollama serve & OLLAMA_PID=$! && \
    sleep 5 && \
    ollama pull phi4-mini && \
    printf 'FROM phi4-mini\nPARAMETER num_thread %s\nPARAMETER num_ctx %s\n' "$NUM_THREAD" "$NUM_CTX" > /tmp/Modelfile && \
    ollama create phi4-mini -f /tmp/Modelfile && \
    rm /tmp/Modelfile && \
    kill $OLLAMA_PID || true

RUN pip install --no-cache-dir httpx uvicorn fastapi

ENV OLLAMA_HOST=0.0.0.0:3000
ENV OLLAMA_KEEP_ALIVE=-1
EXPOSE 3000


# Build & push (this is the sole runtime image; app code is deployed via FaaS codebase):
# docker build --no-cache -t gcr.io/viewo-g/piper/agent/runner/apps/ollama-server:phi4-mini-1.0.5 -f Dockerfile .
# docker push gcr.io/viewo-g/piper/agent/runner/apps/ollama-server:phi4-mini-1.0.5
