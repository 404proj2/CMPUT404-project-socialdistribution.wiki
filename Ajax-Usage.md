Git Stream
==========
In the widget where we load github information, the Ajax is used to dynamically load the content in the from the specific user. 

`    getOutputFromRequest: function(url, callback) {
      var request = new XMLHttpRequest();
      request.open('GET', url);
      request.setRequestHeader('Accept', 'application/vnd.github.v3+json');

      request.onreadystatechange = function() {
        if (request.readyState === 4) {
          if (request.status >= 200 && request.status < 300){
            var data = JSON.parse(request.responseText);
            callback(undefined, data);
          } else {
            callback('request for ' + url + ' yielded status ' + request.status);
          }
        }
      };
`

Bootstrap
=========