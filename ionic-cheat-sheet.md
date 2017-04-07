# helpful site:
http://www.journaldev.com/3358/spring-requestmapping-requestparam-pathvariable-example

# Variable In Path:
    @RequestMapping(value="/method7/{id}")
    @ResponseBody
    public String method7(@PathVariable("id") int id){
    return "method7 with id="+id;
    }
