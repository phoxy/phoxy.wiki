# Where code stored?
With default settings all handlers stored in /api/ folder, at the site root. So you should write it in /api/main.php file.
Function that called by default has name `Reserve`, so you should write it HERE.
```
class main extends api
{
  protected function Reserve()
  {
    // HERE
  }
}
```
# Error message style
`return array("error" => "Hello world");`
# EJS template style
`return array("design" => "hello.ejs");`<br>
You need to create ejs file, like /hello.ejs<br>
Then write to it: `Hello world!!`
# EJS dynamic style
`return array("design" => "dynamic", "data" => array("time" => time()));`<br>
And you need /dynamic.ejs with `Hello world, server time <%= time %>.` content.