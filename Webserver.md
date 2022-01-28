# Microservices
We use an nginx server to host our services.
The webserver runs on port 80 and is available on the web [http://kbqa-pg.cs.upb.de/](http://kbqa-pg.cs.upb.de/).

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
      <td><a href="http://kbqa-pg.cs.upb.de/">/</a></td>
      <td>The main webpage of our system</td>
    </tr>
    <tr>
      <td>App A</td>
      <td>24801</td>
      <td><a href="http://kbqa-pg.cs.upb.de/appA/">/appA/</a></td>
      <td>API endpoint of our approach A</td>
    </tr>
    <tr>
      <td>App B</td>
      <td>24802</td>
      <td><a href="http://kbqa-pg.cs.upb.de/appB/">/appB/</a></td>
      <td>API endpoint of our approach B</td>
    </tr>
    <tr>
      <td>Gerbil</td>
      <td>24804</td>
      <td><a href="http://kbqa-pg.cs.upb.de/gerbil/">/gerbil/</a></td>
      <td>Overview webpage of our GERBIL evaluation results</td>
    </tr>
    <tr>
      <td>Query Embedding</td>
      <td>24805</td>
      <td><a href="http://kbqa-pg.cs.upb.de/embedding_query/">/embedding_query/</a></td>
      <td>API endpoint for our embedding server</td>
    </tr>
  </tbody>
</table>

The ports are used internally for routing and are specified in the `nginx.conf` as well as the `docker-compose.yml`.