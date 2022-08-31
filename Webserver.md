# Microservices
We use an nginx server to host our services.
The webserver runs on port 80 and is available on the web [http://kbqa-pg.cs.upb.de/dev/](http://kbqa-pg.cs.upb.de/dev/).

Through our webserver different microservices are available on the following URLs:

<table>
  <thead>
    <tr>
      <th>Microservice</th>
      <th>Port</th>
      <th>URL</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Website</td>
      <td>24803</td>
      <td><a href="http://kbqa-pg.cs.upb.de/dev/">/</a></td>
      <td>The main webpage of our system</td>
    </tr>
    <tr>
      <td>App A</td>
      <td>24801</td>
      <td><a href="http://kbqa-pg.cs.upb.de/dev/appA/">/appA/</a></td>
      <td>API endpoint of our approach A</td>
    </tr>
    <tr>
      <td>App B</td>
      <td>24802</td>
      <td><a href="http://kbqa-pg.cs.upb.de/dev/appB/">/appB/</a></td>
      <td>API endpoint of our approach B</td>
    </tr>
    <tr>
      <td>Gerbil</td>
      <td>24804</td>
      <td><a href="http://kbqa-pg.cs.upb.de/dev/gerbil/">/gerbil/</a></td>
      <td>Overview webpage of our GERBIL evaluation results</td>
    </tr>
    <tr>
      <td>Query Embedding</td>
      <td>24805</td>
      <td><a href="http://kbqa-pg.cs.upb.de/dev/embedding_query/">/embedding_query/</a></td>
      <td>API endpoint for our embedding server</td>
    </tr>
  </tbody>
</table>

The ports are used internally for routing and are specified in the `nginx.conf` as well as the `docker-compose.yml`.

## Usage
The endpoints of the website and the gerbil results can be accessed by a `GET` request as shown in the table above. The endpoints of `appA` and `appB` can be queried by a `POST` requests containing a `query` parameter, which holds the natural language question. This can look like this:

```python
>>> import requests
>>>
>>> response = requests.post("http://kbqa-pg.cs.upb.de/dev/appA/", data={"query": "What is the capital of Germany?"})
>>> print(response.text)
{"questions":[{"answers":[{"head":{"vars":["uri"]},"results":{"bindings":[{"uri":{"type":"uri","value":"http://dbpedia.org/resource/Berlin"}}]}}],"id":"1","query":{"sparql":"SELECT DISTINCT ?uri where{<http://dbpedia.org/resource/Germany> dbo:capital ?uri }"},"question":[{"language":"en","string":"What is the capital of Germany?"}]}]}
```
Observe that the answer is a json-string formatted in the QALD-format.

## Additional information
In order to evaluate the models using `GERBIL`, use `http://kbqa-pg.cs.upb.de/dev/appA/` or `http://kbqa-pg.cs.upb.de/dev/appB/` for the system. The endpoints are designed to deal with GERBIL requests.

The endpoint of the embedding server (http://kbqa-pg.cs.upb.de/dev/embedding_query/) is currently not available because it takes too much resources to have it running on the VM.