# Where code stored?
With default settings all handlers stored in /api/ folder, at the site root. So you should write it in /api/main.php file.
Function that called by default has name `Reserve`, so you should write it HERE.
class main extends api
{
  protected function Reserve()
  {
    // HERE
  }
}
# Error message style
return array("error" => "Hello world");
# EJS template style
retur
You need to create ejs file, like /hello.ejs
Then write to it: Hello world!!