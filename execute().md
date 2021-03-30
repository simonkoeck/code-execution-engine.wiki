
```javascript
const cee = require("code-execution-engine");

cee
  .execute("print('Hello World')", cee.languages.PYTHON3, [], "", {
    timeout: 5,
  })
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.error(error);
  });
```

### execute(_input_, _language_, [_args_], [_stdin_], [_options_]) → Promise&lt;String&gt;

Returns the result (stdout) of the executed code. If stderr is not empty, an exception will be thrown with the content of stderr.

**_input_**: string – The source code that should be executed.

**_language_**: cee.Language – Pass the language the code is written in, for example, `cee.languages.PYTHON3`. [Supported Lanuages](https://github.com/simonkoeck/code-execution-engine/wiki/supported-languages)

**_args_**: string[] - Command-Line arguments that are passed to the script

**_stdin_**: string - Set the stdin for the script

**_options_**: IExecuteOptions

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_timeout_: number - Max execution time of the script. This option doesn't work on windows. Defaults to `5`