# Exam Rank 06

The goal of **mini_serv** is to create a simple server where client can connect and exchange messages.

The ``extract_message`` and ``str_join`` functions are given to you when passing the exam, they are in ``main.c`` in the subject folder.

## Compilation

You can compile both **mini_serv** with:

```bash
gcc -Wall -Wextra -Werror mini_serv.c -o mini_serv
```

## Usage

You first need to start **mini_serv** on a given port: ``./mini_serv 8081`` for example.

You can then connect with the netcat on the same port as the server ``nc localhost 8081``.  
You can type your message and press ``Enter`` and it will be sent to the server.
You can use these informations during the exam to test if everything works correctly just remeber to open 2 terminals to test clients and to see their messages.

## Resources

* Your own ``webserv``/``ft_irc`` project
