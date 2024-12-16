### Example: ServiceNow Incident Creation via POST Request

```javascript
var requestBody = "{\"u_requested_for\":\"System Administrator\",\"u_short_description\":\"I need to upgrade my Antivirus\",\"u_email_id\":\"system.admin@example.com\",\"u_incident_state\":\"2\"}"; 

var client = new XMLHttpRequest();
client.open("post", "https://dev194827.service-now.com/api/now/import/u_postman_inbound_integration");

client.setRequestHeader('Accept', 'application/json');
client.setRequestHeader('Content-Type', 'application/json');

// Example: UserName="admin", Password="admin" for this code sample.
client.setRequestHeader('Authorization', 'Basic ' + btoa('admin' + ':' + 'admin'));

client.onreadystatechange = function() { 
    if (this.readyState == this.DONE) {
        document.getElementById("response").innerHTML = this.status + this.response;
    }
}; 

client.send(requestBody);
