## Background
The fedora38-utilities project can be run as a standalone [Flask](http://flask.pocoo.org/) or as Python module in other applications by installing through pip or running `python setup.py` from the root directory.

## Configuration
This project follows the Flask-based pattern of creating an `instance` directory off the project's root directory with a `config.py` file that needs the following variables to be set:

<table>
<tr><th>Variable</th>
    <th>Description</th>
    <th>Example</th>
</tr>
<tr>
    <th>REPOSITORY_URL</th>
    <td>Base URL for Fedora 3.8 Server</td>
    <td>"http://fedorahost:8080/fedora"</td>
</tr>
<tr>
    <th>REST_URL</th>
    <td>Rest URL for Fedora</td>
    <td>"http://fedorahost:8080/fedora/objects/"</td>
</tr>
<tr>
    <th>RI_URL</th>
    <td>Resource Index search URL for Fedora</td>
    <td>"http://fedorahost:8080/fedora/risearch"</td>
</tr>
<tr>
    <th>ELASTIC_SEARCH</th>
    <td>URL to Elasticsearch Instance</td>
    <td>"elasticsearch-host"</td>
</tr>
<tr>
    <th>FEDORA_USER</th> 
    <td>Fedora Administrator User name</td>
    <td>"fedoraAdmin"</td>
</tr>
<tr>
    <th>FEDORA_PWD</th>
    <td>Fedora Administrator User Password</td>
    <td>"Passw0rd!"</td>
</tr>
<tr>
    <th>FEDORA_AUTH</th>
     <td>Shortcut Python tuple made of FEDORA_USER and FEDORA_PWD</td>
    <td>(FEDORA_USER, FEDORA_PWD)</td>
</tr>
<tr>
    <th>SECRET_KEY</th>
    <td>Random string of characters to salt hashes in Flask</td>
    <td>"a8e52bf2ee2712852c69e572d80f751e93ae1d2bfdfe5cb4da73c94e47a4514a"</td>
</tr>
</table>