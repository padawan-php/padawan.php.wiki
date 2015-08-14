As of now there are 4 urls(You can see them [here](https://github.com/mkusher/padawan.php/blob/master/src/Application/HTTP/Router.php)):
- complete
- generate
- save
- kill

And there are 3 cli commands(You can see them [here](https://github.com/mkusher/padawan.php/blob/master/src/Application/CLI/Router.php)):
- generate
- save
- plugin

Talking about `/complete` you've just need to send in request uri(query string):
```python
        params = {
            'filepath': filepath.replace(curPath, ""),
            'line': request_data['line_num'],
            'column': request_data['column_num'],
            'path': curPath
        }
```

and file contents in request body.

Talking about `plugin` command you've just need to pass 2 arguments: command name(`add` or `remove`) and plugin name.