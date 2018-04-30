### Terms
* Phoenix: framework for creating elixir OTP apps.
* OTP: erlang framework
* elixir: Superset of erlang. Runs on erlang's BEAM virtual machine.
* mix: elixir build tool. seems to work well, leaner and simpler than sbt.
* ecto: includes elixir modules for database related stuff. works best with postgres
* others: cowboy, ranch, plug...

### Views

Using Phoenix, one can write .html.eex files. Like regular html, but things inside `<%` and `%>` are hijacked, and can specify elixir code/variables in them. Phoenix goes over the files at compile time, and generates actual html and stores it in main memory, which is what is sent to the client.  
  
https://hexdocs.pm/phoenix/views.html  
"The `<%=` and `%>` are from the Elixir EEx project. They enclose executable Elixir code within a template. The `=` tells EEx to print the result. If the `=` is not there, EEx will still execute the code, but there will be no output."  
  
Functions here can be accessed in the corresponding .eex file via `<%= funcname() %>`.  
Data such as strings can be sent as an assign and accessed via `<%= @val %>`.  



