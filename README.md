OpenRouter Reverse Proxy: Ultimate Educational Guide



⚠️ Disclaimer: This guide is strictly for educational purposes. It demonstrates how reverse proxies, load balancing, and caching work with APIs like OpenRouter. Do not use this to violate OpenRouter's Terms of Service or any other API provider's policies. The author and contributors are not responsible for misuse, abuse, or violations of any kind.



📌 Table of Contents





Introduction



How Reverse Proxies Work



Use Cases (Legal & Ethical)



Prerequisites



Step-by-Step Setup



[Option 1: Nginx Reverse Proxy](#option-1-nginx-reverse-proxy)

[Option 2: Cloudflare Workers (Serverless)](#option-2-cloudflare-workers-serverless)

[Option 3: Python Reverse Proxy](#option-3-python-reverse-proxy)

[Option 4: Dockerized Reverse Proxy](#option-4-dockerized-reverse-proxy)



Advanced Configurations



[Load Balancing](#load-balancing)

[Caching](#caching)

[IP Rotation](#ip-rotation)

[Rate Limiting & Throttling](#rate-limiting--throttling)

[SSL/TLS Encryption](#ssltls-encryption)



Reverse Engineering API Behavior



[Inspecting API Headers](#inspecting-api-headers)

[Understanding Rate Limits](#understanding-rate-limits)

[Bypassing Restrictions (Educational)](#bypassing-restrictions-educational)



Diagrams



[System Architecture](#system-architecture)

[Request Flow](#request-flow)



Testing & Debugging



MIT License







**Distribute traffic** across multiple endpoints.

**Cache responses** to reduce latency and costs.

**Load balance** requests to prevent overloading a single server.

**Add security layers** (e.g., SSL, IP filtering).

**Modify requests/responses** (e.g., headers, payloads).









A client sends a request to your reverse proxy.



The proxy forwards the request to the OpenRouter API.



The API responds to the proxy.



The proxy returns the response to the client.



**Performance**: Cache frequent requests.

**Scalability**: Distribute load across multiple API keys/endpoints.

**Security**: Hide your API keys, filter malicious requests.

**Flexibility**: Modify requests/responses on the fly.















































































































Linux (Ubuntu/CentOS).

Nginx/Apache.

Python/Node.js (for custom proxies).

Docker (for containerized setups).





























# Ubuntu/Debian
sudo apt update && sudo apt install nginx -y

# CentOS/RHEL
sudo yum install epel-release -y && sudo yum install nginx -y



sudo nano /etc/nginx/sites-available/openrouter-proxy



server {
    listen 80;
    server_name your-domain.com;  # Replace with your domain or IP

    location / {
        proxy_pass https://openrouter.ai/api/v1/;
        proxy_set_header Host openrouter.ai;
        proxy_set_header X-OpenRouter-App "Your-App-Name";
        proxy_set_header X-OpenRouter-Key "YOUR_API_KEY";
        proxy_set_header User-Agent "Mozilla/5.0";
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Content-Type "application/json";
    }
}

sudo ln -s /etc/nginx/sites-available/openrouter-proxy /etc/nginx/sites-enabled/
sudo nginx -t  # Test configuration
sudo systemctl restart nginx

curl -X POST https://your-domain.com/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "mistralai/mistral-7b-instruct", "messages": [{"role": "user", "content": "Hello"}]}'





Go to [Cloudflare Workers](https://workers.cloudflare.com/) and create a new worker.

addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request));
});

async function handleRequest(request) {
  const url = new URL(request.url);
  const targetUrl = `https://openrouter.ai/api/v1${url.pathname}${url.search}`;

  const headers = new Headers(request.headers);
  headers.set('Host', 'openrouter.ai');
  headers.set('X-OpenRouter-App', 'Your-App-Name');
  headers.set('X-OpenRouter-Key', 'YOUR_API_KEY');
  headers.set('User-Agent', 'Mozilla/5.0');

  const response = await fetch(targetUrl, {
    method: request.method,
    headers: headers,
    body: request.body,
  });

  return new Response(response.body, {
    status: response.status,
    statusText: response.statusText,
    headers: response.headers,
  });
}



Deploy the worker.

Test with:

curl -X POST https://your-worker-url.workers.dev/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "mistralai/mistral-7b-instruct", "messages": [{"role": "user", "content": "Hello"}]}'



pip install flask requests gunicorn



from flask import Flask, request, jsonify
import requests

app = Flask(__name__)

OPENROUTER_API_URL = "https://openrouter.ai/api/v1/chat/completions"
OPENROUTER_API_KEY = "YOUR_API_KEY"

@app.route('/chat/completions', methods=['POST'])
def proxy():
    headers = {
        "X-OpenRouter-App": "Your-App-Name",
        "X-OpenRouter-Key": OPENROUTER_API_KEY,
        "User-Agent": "Mozilla/5.0",
        "Content-Type": "application/json",
    }
    
    response = requests.post(
        OPENROUTER_API_URL,
        headers=headers,
        json=request.json,
    )
    
    return jsonify(response.json()), response.status_code

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)

gunicorn -w 4 -b 0.0.0.0:5000 proxy:app

curl -X POST http://your-server-ip:5000/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "mistralai/mistral-7b-instruct", "messages": [{"role": "user", "content": "Hello"}]}'



FROM nginx:latest

COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass https://openrouter.ai/api/v1/;
        proxy_set_header Host openrouter.ai;
        proxy_set_header X-OpenRouter-App "Your-App-Name";
        proxy_set_header X-OpenRouter-Key "YOUR_API_KEY";
        proxy_set_header User-Agent "Mozilla/5.0";
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}

docker build -t openrouter-proxy .
docker run -p 80:80 openrouter-proxy

curl -X POST http://localhost/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "mistralai/mistral-7b-instruct", "messages": [{"role": "user", "content": "Hello"}]}'







upstream openrouter_backend {
    server openrouter.ai;
}

server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass https://openrouter_backend/api/v1/;
        proxy_set_header Host openrouter.ai;
        proxy_set_header X-OpenRouter-App "Your-App-Name";
        
        # Randomly select an API key
        set $api_key "KEY1";
        if ($remote_addr ~* "^192\.") {
            set $api_key "KEY2";
        }
        if ($remote_addr ~* "^10\.") {
            set $api_key "KEY3";
        }
        
        proxy_set_header X-OpenRouter-Key "$api_key";
        proxy_set_header User-Agent "Mozilla/5.0";
    }
}

from flask import Flask, request, jsonify
import requests
import random

app = Flask(__name__)

OPENROUTER_API_URL = "https://openrouter.ai/api/v1/chat/completions"
API_KEYS = ["KEY1", "KEY2", "KEY3"]

@app.route('/chat/completions', methods=['POST'])
def proxy():
    headers = {
        "X-OpenRouter-App": "Your-App-Name",
        "X-OpenRouter-Key": random.choice(API_KEYS),
        "User-Agent": "Mozilla/5.0",
        "Content-Type": "application/json",
    }
    
    response = requests.post(
        OPENROUTER_API_URL,
        headers=headers,
        json=request.json,
    )
    
    return jsonify(response.json()), response.status_code



proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=openrouter_cache:10m inactive=60m;

server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_cache openrouter_cache;
        proxy_cache_valid 200 302 10m;
        proxy_cache_valid 404 1m;
        proxy_pass https://openrouter.ai/api/v1/;
        proxy_set_header Host openrouter.ai;
        proxy_set_header X-OpenRouter-App "Your-App-Name";
        proxy_set_header X-OpenRouter-Key "YOUR_API_KEY";
    }
}

pip install flask-caching

from flask import Flask, request, jsonify
from flask_caching import Cache
import requests

app = Flask(__name__)
app.config['CACHE_TYPE'] = 'SimpleCache'
app.config['CACHE_DEFAULT_TIMEOUT'] = 300  # 5 minutes
cache = Cache(app)

OPENROUTER_API_URL = "https://openrouter.ai/api/v1/chat/completions"
OPENROUTER_API_KEY = "YOUR_API_KEY"

@app.route('/chat/completions', methods=['POST'])
@cache.cached(timeout=300, query_string=True)
def proxy():
    headers = {
        "X-OpenRouter-App": "Your-App-Name",
        "X-OpenRouter-Key": OPENROUTER_API_KEY,
        "User-Agent": "Mozilla/5.0",
        "Content-Type": "application/json",
    }
    
    response = requests.post(
        OPENROUTER_API_URL,
        headers=headers,
        json=request.json,
    )
    
    return jsonify(response.json()), response.status_code



import requests
from itertools import cycle

proxies = [
    "http://user:pass@ip1:port",
    "http://user:pass@ip2:port",
    # Add more proxies
]
proxy_pool = cycle(proxies)

url = "https://openrouter.ai/api/v1/chat/completions"
headers = {
    "X-OpenRouter-App": "Your-App-Name",
    "X-OpenRouter-Key": "YOUR_API_KEY",
    "User-Agent": "Mozilla/5.0",
    "Content-Type": "application/json",
}

data = {"model": "mistralai/mistral-7b-instruct", "messages": [{"role": "user", "content": "Hello"}]}

proxy = next(proxy_pool)
response = requests.post(url, headers=headers, json=data, proxies={"http": proxy, "https": proxy})
print(response.json())

sudo apt install tor

import requests

session = requests.session()
session.proxies = {
    'http': 'socks5h://127.0.0.1:9050',
    'https': 'socks5h://127.0.0.1:9050'
}

url = "https://openrouter.ai/api/v1/chat/completions"
headers = {
    "X-OpenRouter-App": "Your-App-Name",
    "X-OpenRouter-Key": "YOUR_API_KEY",
    "User-Agent": "Mozilla/5.0",
    "Content-Type": "application/json",
}

data = {"model": "mistralai/mistral-7b-instruct", "messages": [{"role": "user", "content": "Hello"}]}
response = session.post(url, headers=headers, json=data)
print(response.json())



http {
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

    server {
        listen 80;
        server_name your-domain.com;

        location / {
            limit_req zone=api_limit burst=20 nodelay;
            proxy_pass https://openrouter.ai/api/v1/;
            proxy_set_header Host openrouter.ai;
            proxy_set_header X-OpenRouter-App "Your-App-Name";
            proxy_set_header X-OpenRouter-Key "YOUR_API_KEY";
        }
    }
}

pip install flask-limiter

from flask import Flask, request, jsonify
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address
import requests

app = Flask(__name__)
limiter = Limiter(app, key_func=get_remote_address)

OPENROUTER_API_URL = "https://openrouter.ai/api/v1/chat/completions"
OPENROUTER_API_KEY = "YOUR_API_KEY"

@app.route('/chat/completions', methods=['POST'])
@limiter.limit("10 per second")
def proxy():
    headers = {
        "X-OpenRouter-App": "Your-App-Name",
        "X-OpenRouter-Key": OPENROUTER_API_KEY,
        "User-Agent": "Mozilla/5.0",
        "Content-Type": "application/json",
    }
    
    response = requests.post(
        OPENROUTER_API_URL,
        headers=headers,
        json=request.json,
    )
    
    return jsonify(response.json()), response.status_code



sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d your-domain.com

sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/nginx-selfsigned.key -out /etc/ssl/certs/nginx-selfsigned.crt



server {
    listen 443 ssl;
    server_name your-domain.com;

    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;

    location / {
        proxy_pass https://openrouter.ai/api/v1/;
        proxy_set_header Host openrouter.ai;
        proxy_set_header X-OpenRouter-App "Your-App-Name";
        proxy_set_header X-OpenRouter-Key "YOUR_API_KEY";
    }
}







curl -v -X POST https://openrouter.ai/api/v1/chat/completions \
  -H "X-OpenRouter-App: Your-App-Name" \
  -H "X-OpenRouter-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "mistralai/mistral-7b-instruct", "messages": [{"role": "user", "content": "Hello"}]}'





`RateLimit-Limit`: Total requests allowed.

`RateLimit-Remaining`: Requests remaining.

`RateLimit-Reset`: Time until reset.

`X-RateLimit-Limit`: Alternative rate limit header.









Per-Key Limits: X requests per minute/hour.



Per-IP Limits: Y requests per minute/hour.



Per-App Limits: Z requests per minute/hour.



HTTP/1.1 200 OK
RateLimit-Limit: 100
RateLimit-Remaining: 99
RateLimit-Reset: 60

















import random
API_KEYS = ["KEY1", "KEY2", "KEY3"]
headers = {"X-OpenRouter-Key": random.choice(API_KEYS)}









proxies = ["http://ip1:port", "http://ip2:port"]
proxy = random.choice(proxies)
response = requests.post(url, proxies={"https": proxy})









import time
time.sleep(1)  # 1 request per second









from flask_caching import Cache
@cache.cached(timeout=300)
def proxy():
    # Your proxy logic









curl -X GET https://openrouter.ai/api/v1/models \
  -H "X-OpenRouter-Key: YOUR_API_KEY"





graph TD
    A[Client] -->|Request| B[Reverse Proxy]
    B -->|Forward Request| C[OpenRouter API]
    C -->|Response| B
    B -->|Return Response| A
    
    subgraph Reverse Proxy
        B --> D[Load Balancer]
        B --> E[Cache]
        B --> F[IP Rotation]
        B --> G[Rate Limiter]
    end



sequenceDiagram
    participant Client
    participant Proxy
    participant OpenRouter
    
    Client->>Proxy: POST /chat/completions
    Proxy->>OpenRouter: Forward Request (Modified Headers)
    OpenRouter-->>Proxy: Response
    Proxy-->>Client: Return Response (Cached/Modified)





curl -v -X POST https://your-proxy-domain.com/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "mistralai/mistral-7b-instruct", "messages": [{"role": "user", "content": "Hello"}]}'

sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log

flask run --debug

sudo tcpdump -i eth0 -A 'port 80 or port 443'



MIT License

Copyright (c) 2026 Samia Aurangzeb

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.







