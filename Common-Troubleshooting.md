### WindowsError: [Error 2] The System can't find the specified file

```
Daemon process failed with next parameters: [u'python', '-B', 'jedi_daemon.py', '-p', '', '-f', u'required'] {'stdout': -1, 'startupinfo': <subprocess.STARTUPINFO instance at 0x00000000036A8E48>, 'stdin': -1, 'stderr': -1, 'bufsize': -1, 'cwd': 'C:\\Users\\jonas\\AppData\\Roaming\\Sublime Text 2\\Packages\\Jedi - Python autocompletion', 'universal_newlines': True}
Daemon process failed with next parameters: [u'python', '-B', 'jedi_daemon.py', '-p', '', '-f', u'required'] {'stdout': -1, 'startupinfo': <subprocess.STARTUPINFO instance at 0x00000000036A8E48>, 'stdin': -1, 'stderr': -1, 'bufsize': -1, 'cwd': 'C:\\Users\\jonas\\AppData\\Roaming\\Sublime Text 2\\Packages\\Jedi - Python autocompletion', 'universal_newlines': True}
Daemon process failed with next parameters: [u'python', '-B', 'jedi_daemon.py', '-p', '', '-f', u'required'] {'stdout': -1, 'startupinfo': <subprocess.STARTUPINFO instance at 0x00000000036A8E48>, 'stdin': -1, 'stderr': -1, 'bufsize': -1, 'cwd': 'C:\\Users\\jonas\\AppData\\Roaming\\Sublime Text 2\\Packages\\Jedi - Python autocompletion', 'universal_newlines': True}
Traceback (most recent call last):
  File ".\sublime_plugin.py", line 236, in on_query_completions
  File ".\sublime_jedi.py", line 206, in on_query_completions
  File ".\sublime_jedi.py", line 59, in ask_daemon
  File ".\utils.py", line 129, in start_daemon
  File ".\subprocess.py", line 633, in __init__
  File ".\subprocess.py", line 842, in _execute_child
WindowsError: [Error 2] The System can't find the specified file
```

```
Traceback (most recent call last):
  File "./sublime_plugin.py", line 362, in run_
  File "./sublime_jedi.py", line 102, in run
  File "./sublime_jedi.py", line 59, in ask_daemon
  File "./utils.py", line 127, in start_daemon
  File ".\subprocess.py", line 633, in __init__
  File ".\subprocess.py", line 1139, in _execute_child
OSError: [Errno 2] File/Path Not Found
```

**Why?**

System could not found 'python'. 

**Possible Solution**

Check yours path to python interpreter in settings.
