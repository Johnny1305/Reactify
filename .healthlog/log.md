## Chequeo del 2026-08-20 11:38 UTC
- Bugs/estilo (flake8): 133 avisos
- Seguridad (bandit): 16 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

## Chequeo del 2026-08-20 11:49 UTC
- Bugs/estilo (flake8): 133 avisos
- Seguridad (bandit): 16 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

## Chequeo del 2026-08-20 12:33 UTC
- Bugs/estilo (flake8): 133 avisos
- Seguridad (bandit): 16 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:15:1: E302 expected 2 blank lines, found 1
./main.py:20:1: W293 blank line contains whitespace
./main.py:23:1: W293 blank line contains whitespace
./main.py:26:1: W293 blank line contains whitespace
./main.py:39:1: W293 blank line contains whitespace
./main.py:43:1: E302 expected 2 blank lines, found 1
./main.py:46:1: W293 blank line contains whitespace
./main.py:58:1: W293 blank line contains whitespace
./main.py:61:1: W293 blank line contains whitespace
./main.py:68:1: W293 blank line contains whitespace
./main.py:70:1: W293 blank line contains whitespace
./main.py:74:1: W293 blank line contains whitespace
./main.py:117:1: W293 blank line contains whitespace
./main.py:120:1: W293 blank line contains whitespace
./main.py:125:1: E302 expected 2 blank lines, found 1
./main.py:129:1: W293 blank line contains whitespace
./main.py:131:21: W291 trailing whitespace
./main.py:132:24: W291 trailing whitespace
./main.py:133:21: W291 trailing whitespace
./main.py:134:36: W291 trailing whitespace
./main.py:135:36: W291 trailing whitespace
./main.py:144:13: E722 do not use bare 'except'
./main.py:153:1: W293 blank line contains whitespace
./main.py:159:1: W293 blank line contains whitespace
./main.py:169:1: W293 blank line contains whitespace
./main.py:179:1: W293 blank line contains whitespace
./main.py:184:1: E302 expected 2 blank lines, found 1
./main.py:187:121: E501 line too long (123 > 120 characters)
./main.py:195:1: E302 expected 2 blank lines, found 1
./main.py:201:1: W293 blank line contains whitespace
./main.py:204:1: W293 blank line contains whitespace
./main.py:211:121: E501 line too long (174 > 120 characters)
./main.py:227:1: E302 expected 2 blank lines, found 1
./main.py:245:38: F541 f-string is missing placeholders
./main.py:247:1: W293 blank line contains whitespace
./main.py:249:38: F541 f-string is missing placeholders
./main.py:253:1: W293 blank line contains whitespace
./main.py:258:1: W293 blank line contains whitespace
./main.py:261:121: E501 line too long (126 > 120 characters)
./main.py:270:42: F541 f-string is missing placeholders
./main.py:283:1: W293 blank line contains whitespace
./main.py:287:1: E302 expected 2 blank lines, found 1
./main.py:291:1: E302 expected 2 blank lines, found 1
./main.py:317:1: E302 expected 2 blank lines, found 1
./main.py:332:1: W293 blank line contains whitespace
./main.py:335:1: W293 blank line contains whitespace
./main.py:338:37: W291 trailing whitespace
./main.py:339:121: E501 line too long (122 > 120 characters)
./main.py:349:121: E501 line too long (161 > 120 characters)
./main.py:364:121: E501 line too long (160 > 120 characters)
./main.py:389:42: F541 f-string is missing placeholders
./main.py:390:1: W293 blank line contains whitespace
./main.py:414:1: E302 expected 2 blank lines, found 1
./main.py:420:1: E302 expected 2 blank lines, found 1
./main.py:422:1: W293 blank line contains whitespace
./main.py:426:1: W293 blank line contains whitespace
./main.py:429:1: E302 expected 2 blank lines, found 1
./main.py:432:1: W293 blank line contains whitespace
./main.py:436:1: W293 blank line contains whitespace
./main.py:438:121: E501 line too long (128 > 120 characters)
./main.py:439:1: W293 blank line contains whitespace
./main.py:441:1: W293 blank line contains whitespace
./main.py:444:1: W293 blank line contains whitespace
./main.py:448:1: W293 blank line contains whitespace
./main.py:450:26: W291 trailing whitespace
./main.py:451:30: W291 trailing whitespace
./main.py:456:1: W293 blank line contains whitespace
./main.py:459:30: W291 trailing whitespace
./main.py:460:41: W291 trailing whitespace
./main.py:466:1: W293 blank line contains whitespace
./main.py:472:1: W293 blank line contains whitespace
./main.py:477:1: W293 blank line contains whitespace
./main.py:480:1: W293 blank line contains whitespace
./main.py:483:1: W293 blank line contains whitespace
./main.py:492:1: E302 expected 2 blank lines, found 1
./main.py:495:1: E302 expected 2 blank lines, found 1
./main.py:499:1: E302 expected 2 blank lines, found 1
./main.py:503:1: W293 blank line contains whitespace
./main.py:510:1: W293 blank line contains whitespace
./main.py:512:1: W293 blank line contains whitespace
./main.py:514:1: W293 blank line contains whitespace
./main.py:520:1: W293 blank line contains whitespace
./main.py:530:121: E501 line too long (137 > 120 characters)
./main.py:533:1: W293 blank line contains whitespace
./main.py:538:1: W293 blank line contains whitespace
./main.py:540:1: W293 blank line contains whitespace
./main.py:542:19: W291 trailing whitespace
./main.py:543:46: W291 trailing whitespace
./main.py:549:1: W293 blank line contains whitespace
./main.py:551:19: W291 trailing whitespace
./main.py:552:18: W291 trailing whitespace
./main.py:553:18: W291 trailing whitespace
./main.py:561:1: E302 expected 2 blank lines, found 1
./main.py:565:1: W293 blank line contains whitespace
./main.py:567:56: W291 trailing whitespace
./main.py:568:33: W291 trailing whitespace
./main.py:569:67: W291 trailing whitespace
./main.py:574:1: W293 blank line contains whitespace
./main.py:581:1: E302 expected 2 blank lines, found 1
./main.py:587:1: E305 expected 2 blank lines after class or function definition, found 1
./main.py:587:18: F541 f-string is missing placeholders
./main.py:588:1: E302 expected 2 blank lines, found 0
./main.py:599:1: E302 expected 2 blank lines, found 1
./main.py:605:5: E722 do not use bare 'except'
./main.py:632:1: W293 blank line contains whitespace
./main.py:638:121: E501 line too long (143 > 120 characters)
./main.py:644:1: E302 expected 2 blank lines, found 1
./main.py:648:1: E305 expected 2 blank lines after class or function definition, found 1
./main.py:650:1: E302 expected 2 blank lines, found 1
./main.py:657:5: E722 do not use bare 'except'
./main.py:669:25: W291 trailing whitespace
./main.py:670:41: W291 trailing whitespace
./main.py:676:25: W291 trailing whitespace
./main.py:696:1: W293 blank line contains whitespace
./main.py:710:1: E302 expected 2 blank lines, found 1
./main.py:715:1: E302 expected 2 blank lines, found 1
./main.py:716:5: F824 `global tooltip` is unused: name is never assigned in scope
./main.py:720:1: E302 expected 2 blank lines, found 1
./main.py:723:1: W293 blank line contains whitespace
./main.py:727:1: E302 expected 2 blank lines, found 1
./main.py:744:1: E305 expected 2 blank lines after class or function definition, found 1
./main.py:752:1: E722 do not use bare 'except'
./main.py:789:22: W291 trailing whitespace
./main.py:790:62: W291 trailing whitespace
./main.py:818:1: W293 blank line contains whitespace
./main.py:822:121: E501 line too long (158 > 120 characters)
./main.py:843:121: E501 line too long (136 > 120 characters)
./main.py:851:121: E501 line too long (129 > 120 characters)
./main.py:862:20: W291 trailing whitespace
./main.py:863:17: W291 trailing whitespace
./main.py:864:16: W291 trailing whitespace
./main.py:865:16: W291 trailing whitespace
./main.py:872:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
Run started:2026-08-20 12:33:11.762968+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:2:0
1	import os
2	import subprocess
3	import threading

--------------------------------------------------
>> Issue: [B113:request_without_timeout] Call to requests without timeout
   Severity: Medium   Confidence: Low
   CWE: CWE-400 (https://cwe.mitre.org/data/definitions/400.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b113_request_without_timeout.html
   Location: ./main.py:18:19
17	        github_api_url = "https://api.github.com/repos/Johnny1305/Reactify/releases/latest"
18	        response = requests.get(github_api_url)
19	        response.raise_for_status()

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:49:18
48	            command,
49	            shell=True,
50	            cwd=cwd,
51	            stdout=subprocess.PIPE,
52	            stderr=subprocess.STDOUT,
53	            stdin=subprocess.PIPE,
54	            text=True,
55	            bufsize=1,
56	            universal_newlines=True
57	        )
58	        
59	        response_index = 0
60	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:132:18
131	            command, 
132	            shell=True, 
133	            cwd=cwd, 
134	            stdout=subprocess.PIPE, 
135	            stderr=subprocess.PIPE, 
136	            text=True,
137	            stdin=subprocess.PIPE
138	        )
139	
140	        if auto_confirm:
141	            try:

--------------------------------------------------
>> Issue: [B110:try_except_pass] Try, Except, Pass detected.
   Severity: Low   Confidence: High
   CWE: CWE-703 (https://cwe.mitre.org/data/definitions/703.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b110_try_except_pass.html
   Location: ./main.py:144:12
143	                process.stdin.flush()
144	            except:
145	                pass
146	

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:187:21
186	        try:
187	            result = subprocess.run(f"npm view {package_name} versions --json", shell=True, capture_output=True, text=True)
188	            versions = json.loads(result.stdout)

--------------------------------------------------
>> Issue: [B607:start_process_with_partial_path] Starting a process with a partial executable path
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b607_start_process_with_partial_path.html
   Location: ./main.py:293:17
292	    try:
293	        result = subprocess.run("tsc --version", shell=True, capture_output=True, text=True)
294	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True seems safe, but may be changed in the future, consider rewriting without shell
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:293:17
292	    try:
293	        result = subprocess.run("tsc --version", shell=True, capture_output=True, text=True)
294	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B607:start_process_with_partial_path] Starting a process with a partial executable path
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b607_start_process_with_partial_path.html
   Location: ./main.py:303:25
302	            if success:
303	                result = subprocess.run("tsc --version", shell=True, capture_output=True, text=True)
304	                if result.returncode == 0:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True seems safe, but may be changed in the future, consider rewriting without shell
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:303:25
302	            if success:
303	                result = subprocess.run("tsc --version", shell=True, capture_output=True, text=True)
304	                if result.returncode == 0:

--------------------------------------------------
>> Issue: [B606:start_process_with_no_shell] Starting a process without a shell.
   Severity: Low   Confidence: Medium
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b606_start_process_with_no_shell.html
   Location: ./main.py:402:16
401	            if os.name == "nt":
402	                os.startfile(full_path)
403	            else:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:404:16
403	            else:
404	                subprocess.Popen(["xdg-open" if os.uname().sysname != "Darwin" else "open", full_path])
405	

--------------------------------------------------
>> Issue: [B113:request_without_timeout] Call to requests without timeout
   Severity: Medium   Confidence: Low
   CWE: CWE-400 (https://cwe.mitre.org/data/definitions/400.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b113_request_without_timeout.html
   Location: ./main.py:590:19
589	    try:
590	        response = requests.get(GITHUB_API_URL)
591	        if response.status_code == 200:

--------------------------------------------------
>> Issue: [B110:try_except_pass] Try, Except, Pass detected.
   Severity: Low   Confidence: High
   CWE: CWE-703 (https://cwe.mitre.org/data/definitions/703.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b110_try_except_pass.html
   Location: ./main.py:605:4
604	        info_window.iconbitmap("logo.ico")
605	    except:
606	        pass
607	    info_window.resizable(False, False)

--------------------------------------------------
>> Issue: [B110:try_except_pass] Try, Except, Pass detected.
   Severity: Low   Confidence: High
   CWE: CWE-703 (https://cwe.mitre.org/data/definitions/703.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b110_try_except_pass.html
   Location: ./main.py:657:4
656	        donation_window.iconbitmap("logo.ico")
657	    except:
658	        pass
659	    donation_window.attributes("-topmost", True)

--------------------------------------------------
>> Issue: [B110:try_except_pass] Try, Except, Pass detected.
   Severity: Low   Confidence: High
   CWE: CWE-703 (https://cwe.mitre.org/data/definitions/703.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b110_try_except_pass.html
   Location: ./main.py:752:0
751	    root.iconbitmap("logo.ico")
752	except:
753	    pass
754	

--------------------------------------------------

Code scanned:
	Total lines of code: 712
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 0

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 11
		Medium: 2
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 2
		Medium: 1
		High: 13
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-08-21 08:42 UTC
- Bugs/estilo (flake8): 133 avisos
- Seguridad (bandit): 16 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:15:1: E302 expected 2 blank lines, found 1
./main.py:20:1: W293 blank line contains whitespace
./main.py:23:1: W293 blank line contains whitespace
./main.py:26:1: W293 blank line contains whitespace
./main.py:39:1: W293 blank line contains whitespace
./main.py:43:1: E302 expected 2 blank lines, found 1
./main.py:46:1: W293 blank line contains whitespace
./main.py:58:1: W293 blank line contains whitespace
./main.py:61:1: W293 blank line contains whitespace
./main.py:68:1: W293 blank line contains whitespace
./main.py:70:1: W293 blank line contains whitespace
./main.py:74:1: W293 blank line contains whitespace
./main.py:117:1: W293 blank line contains whitespace
./main.py:120:1: W293 blank line contains whitespace
./main.py:125:1: E302 expected 2 blank lines, found 1
./main.py:129:1: W293 blank line contains whitespace
./main.py:131:21: W291 trailing whitespace
./main.py:132:24: W291 trailing whitespace
./main.py:133:21: W291 trailing whitespace
./main.py:134:36: W291 trailing whitespace
./main.py:135:36: W291 trailing whitespace
./main.py:144:13: E722 do not use bare 'except'
./main.py:153:1: W293 blank line contains whitespace
./main.py:159:1: W293 blank line contains whitespace
./main.py:169:1: W293 blank line contains whitespace
./main.py:179:1: W293 blank line contains whitespace
./main.py:184:1: E302 expected 2 blank lines, found 1
./main.py:187:121: E501 line too long (123 > 120 characters)
./main.py:195:1: E302 expected 2 blank lines, found 1
./main.py:201:1: W293 blank line contains whitespace
./main.py:204:1: W293 blank line contains whitespace
./main.py:211:121: E501 line too long (174 > 120 characters)
./main.py:227:1: E302 expected 2 blank lines, found 1
./main.py:245:38: F541 f-string is missing placeholders
./main.py:247:1: W293 blank line contains whitespace
./main.py:249:38: F541 f-string is missing placeholders
./main.py:253:1: W293 blank line contains whitespace
./main.py:258:1: W293 blank line contains whitespace
./main.py:261:121: E501 line too long (126 > 120 characters)
./main.py:270:42: F541 f-string is missing placeholders
./main.py:283:1: W293 blank line contains whitespace
./main.py:287:1: E302 expected 2 blank lines, found 1
./main.py:291:1: E302 expected 2 blank lines, found 1
./main.py:317:1: E302 expected 2 blank lines, found 1
./main.py:332:1: W293 blank line contains whitespace
./main.py:335:1: W293 blank line contains whitespace
./main.py:338:37: W291 trailing whitespace
./main.py:339:121: E501 line too long (122 > 120 characters)
./main.py:349:121: E501 line too long (161 > 120 characters)
./main.py:364:121: E501 line too long (160 > 120 characters)
./main.py:389:42: F541 f-string is missing placeholders
./main.py:390:1: W293 blank line contains whitespace
./main.py:414:1: E302 expected 2 blank lines, found 1
./main.py:420:1: E302 expected 2 blank lines, found 1
./main.py:422:1: W293 blank line contains whitespace
./main.py:426:1: W293 blank line contains whitespace
./main.py:429:1: E302 expected 2 blank lines, found 1
./main.py:432:1: W293 blank line contains whitespace
./main.py:436:1: W293 blank line contains whitespace
./main.py:438:121: E501 line too long (128 > 120 characters)
./main.py:439:1: W293 blank line contains whitespace
./main.py:441:1: W293 blank line contains whitespace
./main.py:444:1: W293 blank line contains whitespace
./main.py:448:1: W293 blank line contains whitespace
./main.py:450:26: W291 trailing whitespace
./main.py:451:30: W291 trailing whitespace
./main.py:456:1: W293 blank line contains whitespace
./main.py:459:30: W291 trailing whitespace
./main.py:460:41: W291 trailing whitespace
./main.py:466:1: W293 blank line contains whitespace
./main.py:472:1: W293 blank line contains whitespace
./main.py:477:1: W293 blank line contains whitespace
./main.py:480:1: W293 blank line contains whitespace
./main.py:483:1: W293 blank line contains whitespace
./main.py:492:1: E302 expected 2 blank lines, found 1
./main.py:495:1: E302 expected 2 blank lines, found 1
./main.py:499:1: E302 expected 2 blank lines, found 1
./main.py:503:1: W293 blank line contains whitespace
./main.py:510:1: W293 blank line contains whitespace
./main.py:512:1: W293 blank line contains whitespace
./main.py:514:1: W293 blank line contains whitespace
./main.py:520:1: W293 blank line contains whitespace
./main.py:530:121: E501 line too long (137 > 120 characters)
./main.py:533:1: W293 blank line contains whitespace
./main.py:538:1: W293 blank line contains whitespace
./main.py:540:1: W293 blank line contains whitespace
./main.py:542:19: W291 trailing whitespace
./main.py:543:46: W291 trailing whitespace
./main.py:549:1: W293 blank line contains whitespace
./main.py:551:19: W291 trailing whitespace
./main.py:552:18: W291 trailing whitespace
./main.py:553:18: W291 trailing whitespace
./main.py:561:1: E302 expected 2 blank lines, found 1
./main.py:565:1: W293 blank line contains whitespace
./main.py:567:56: W291 trailing whitespace
./main.py:568:33: W291 trailing whitespace
./main.py:569:67: W291 trailing whitespace
./main.py:574:1: W293 blank line contains whitespace
./main.py:581:1: E302 expected 2 blank lines, found 1
./main.py:587:1: E305 expected 2 blank lines after class or function definition, found 1
./main.py:587:18: F541 f-string is missing placeholders
./main.py:588:1: E302 expected 2 blank lines, found 0
./main.py:599:1: E302 expected 2 blank lines, found 1
./main.py:605:5: E722 do not use bare 'except'
./main.py:632:1: W293 blank line contains whitespace
./main.py:638:121: E501 line too long (143 > 120 characters)
./main.py:644:1: E302 expected 2 blank lines, found 1
./main.py:648:1: E305 expected 2 blank lines after class or function definition, found 1
./main.py:650:1: E302 expected 2 blank lines, found 1
./main.py:657:5: E722 do not use bare 'except'
./main.py:669:25: W291 trailing whitespace
./main.py:670:41: W291 trailing whitespace
./main.py:676:25: W291 trailing whitespace
./main.py:696:1: W293 blank line contains whitespace
./main.py:710:1: E302 expected 2 blank lines, found 1
./main.py:715:1: E302 expected 2 blank lines, found 1
./main.py:716:5: F824 `global tooltip` is unused: name is never assigned in scope
./main.py:720:1: E302 expected 2 blank lines, found 1
./main.py:723:1: W293 blank line contains whitespace
./main.py:727:1: E302 expected 2 blank lines, found 1
./main.py:744:1: E305 expected 2 blank lines after class or function definition, found 1
./main.py:752:1: E722 do not use bare 'except'
./main.py:789:22: W291 trailing whitespace
./main.py:790:62: W291 trailing whitespace
./main.py:818:1: W293 blank line contains whitespace
./main.py:822:121: E501 line too long (158 > 120 characters)
./main.py:843:121: E501 line too long (136 > 120 characters)
./main.py:851:121: E501 line too long (129 > 120 characters)
./main.py:862:20: W291 trailing whitespace
./main.py:863:17: W291 trailing whitespace
./main.py:864:16: W291 trailing whitespace
./main.py:865:16: W291 trailing whitespace
./main.py:872:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
Run started:2026-08-21 08:42:09.479746+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:2:0
1	import os
2	import subprocess
3	import threading

--------------------------------------------------
>> Issue: [B113:request_without_timeout] Call to requests without timeout
   Severity: Medium   Confidence: Low
   CWE: CWE-400 (https://cwe.mitre.org/data/definitions/400.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b113_request_without_timeout.html
   Location: ./main.py:18:19
17	        github_api_url = "https://api.github.com/repos/Johnny1305/Reactify/releases/latest"
18	        response = requests.get(github_api_url)
19	        response.raise_for_status()

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:49:18
48	            command,
49	            shell=True,
50	            cwd=cwd,
51	            stdout=subprocess.PIPE,
52	            stderr=subprocess.STDOUT,
53	            stdin=subprocess.PIPE,
54	            text=True,
55	            bufsize=1,
56	            universal_newlines=True
57	        )
58	        
59	        response_index = 0
60	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:132:18
131	            command, 
132	            shell=True, 
133	            cwd=cwd, 
134	            stdout=subprocess.PIPE, 
135	            stderr=subprocess.PIPE, 
136	            text=True,
137	            stdin=subprocess.PIPE
138	        )
139	
140	        if auto_confirm:
141	            try:

--------------------------------------------------
>> Issue: [B110:try_except_pass] Try, Except, Pass detected.
   Severity: Low   Confidence: High
   CWE: CWE-703 (https://cwe.mitre.org/data/definitions/703.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b110_try_except_pass.html
   Location: ./main.py:144:12
143	                process.stdin.flush()
144	            except:
145	                pass
146	

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:187:21
186	        try:
187	            result = subprocess.run(f"npm view {package_name} versions --json", shell=True, capture_output=True, text=True)
188	            versions = json.loads(result.stdout)

--------------------------------------------------
>> Issue: [B607:start_process_with_partial_path] Starting a process with a partial executable path
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b607_start_process_with_partial_path.html
   Location: ./main.py:293:17
292	    try:
293	        result = subprocess.run("tsc --version", shell=True, capture_output=True, text=True)
294	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True seems safe, but may be changed in the future, consider rewriting without shell
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:293:17
292	    try:
293	        result = subprocess.run("tsc --version", shell=True, capture_output=True, text=True)
294	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B607:start_process_with_partial_path] Starting a process with a partial executable path
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b607_start_process_with_partial_path.html
   Location: ./main.py:303:25
302	            if success:
303	                result = subprocess.run("tsc --version", shell=True, capture_output=True, text=True)
304	                if result.returncode == 0:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True seems safe, but may be changed in the future, consider rewriting without shell
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:303:25
302	            if success:
303	                result = subprocess.run("tsc --version", shell=True, capture_output=True, text=True)
304	                if result.returncode == 0:

--------------------------------------------------
>> Issue: [B606:start_process_with_no_shell] Starting a process without a shell.
   Severity: Low   Confidence: Medium
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b606_start_process_with_no_shell.html
   Location: ./main.py:402:16
401	            if os.name == "nt":
402	                os.startfile(full_path)
403	            else:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:404:16
403	            else:
404	                subprocess.Popen(["xdg-open" if os.uname().sysname != "Darwin" else "open", full_path])
405	

--------------------------------------------------
>> Issue: [B113:request_without_timeout] Call to requests without timeout
   Severity: Medium   Confidence: Low
   CWE: CWE-400 (https://cwe.mitre.org/data/definitions/400.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b113_request_without_timeout.html
   Location: ./main.py:590:19
589	    try:
590	        response = requests.get(GITHUB_API_URL)
591	        if response.status_code == 200:

--------------------------------------------------
>> Issue: [B110:try_except_pass] Try, Except, Pass detected.
   Severity: Low   Confidence: High
   CWE: CWE-703 (https://cwe.mitre.org/data/definitions/703.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b110_try_except_pass.html
   Location: ./main.py:605:4
604	        info_window.iconbitmap("logo.ico")
605	    except:
606	        pass
607	    info_window.resizable(False, False)

--------------------------------------------------
>> Issue: [B110:try_except_pass] Try, Except, Pass detected.
   Severity: Low   Confidence: High
   CWE: CWE-703 (https://cwe.mitre.org/data/definitions/703.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b110_try_except_pass.html
   Location: ./main.py:657:4
656	        donation_window.iconbitmap("logo.ico")
657	    except:
658	        pass
659	    donation_window.attributes("-topmost", True)

--------------------------------------------------
>> Issue: [B110:try_except_pass] Try, Except, Pass detected.
   Severity: Low   Confidence: High
   CWE: CWE-703 (https://cwe.mitre.org/data/definitions/703.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b110_try_except_pass.html
   Location: ./main.py:752:0
751	    root.iconbitmap("logo.ico")
752	except:
753	    pass
754	

--------------------------------------------------

Code scanned:
	Total lines of code: 712
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 0

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 11
		Medium: 2
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 2
		Medium: 1
		High: 13
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-08-22 08:32 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-08-22 08:32:09.278037+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-08-23 08:32 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-08-23 08:32:33.186200+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-08-24 08:50 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-08-24 08:50:15.778951+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-08-25 08:44 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-08-25 08:44:19.405128+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-08-26 08:45 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-08-26 08:45:53.234098+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-08-27 18:56 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-08-27 18:56:28.322277+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-08-28 19:57 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-08-28 19:57:24.435167+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-08-29 13:40 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-08-29 13:40:55.094882+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-08-30 13:38 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-08-30 13:38:47.160004+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-08-31 15:56 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-08-31 15:56:39.596277+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-01 13:13 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-01 13:13:06.153281+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-02 12:37 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-02 12:37:24.978222+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-03 12:40 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-03 12:40:11.098801+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-04 12:34 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-04 12:34:12.582260+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-05 11:42 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-05 11:42:34.062803+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-06 12:00 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-06 12:00:26.084605+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-07 14:03 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-07 14:03:36.565606+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-08 12:41 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-08 12:41:05.179533+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-09 12:47 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-09 12:47:58.018634+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-10 12:45 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-10 12:45:51.388996+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-11 12:40 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-11 12:40:29.040709+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-12 12:00 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-12 12:00:41.858601+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-13 13:09 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-13 13:09:57.998061+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-14 14:48 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-14 14:48:58.527660+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-15 13:15 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-15 13:15:17.127375+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-16 13:13 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-16 13:13:39.702925+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-17 13:08 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-17 13:08:28.936029+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-18 12:47 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-18 12:47:05.827100+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-19 12:20 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-19 12:20:14.068208+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-20 12:54 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-20 12:54:57.958032+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-21 14:55 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-21 14:55:00.956984+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-22 13:11 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-22 13:11:42.509069+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-23 13:25 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-23 13:25:59.626531+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-24 13:21 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-24 13:21:20.594238+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-25 13:21 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-25 13:21:25.642932+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-26 12:44 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-26 12:44:27.870340+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-27 13:37 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-27 13:37:02.862554+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-28 16:33 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-28 16:33:03.233541+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-29 14:41 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-29 14:41:24.775286+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-09-30 14:42 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-09-30 14:42:47.724173+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-01 15:11 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-01 15:11:46.362038+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-02 14:32 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-02 14:32:17.121695+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-03 13:07 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-03 13:07:50.667099+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-04 13:47 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-04 13:47:19.717174+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-05 16:54 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-05 16:54:05.383496+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-06 14:50 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.16
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-06 14:50:21.657198+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-07 15:18 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-07 15:18:56.633100+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-08 15:19 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-08 15:19:07.400077+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-09 15:03 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-09 15:03:15.609112+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-10 14:18 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-10 14:18:44.044312+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-11 14:43 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-11 14:43:58.640075+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-12 17:29 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-12 17:29:42.221329+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-13 15:39 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-13 15:39:45.410288+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-14 13:24 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-14 13:24:53.452274+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-15 13:09 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-15 13:09:45.846459+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-16 13:04 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-16 13:04:15.630672+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-17 12:01 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-17 12:01:17.193972+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-18 12:29 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-18 12:29:23.938706+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-19 15:20 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-19 15:20:38.206939+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-20 13:23 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-20 13:23:57.108327+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-21 13:33 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-21 13:33:25.022302+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-22 13:34 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-22 13:34:36.931675+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-23 13:10 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-23 13:10:26.990275+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-24 12:29 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-24 12:29:21.956700+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-25 13:00 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-25 13:00:51.450981+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-26 14:55 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-26 14:55:47.816119+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-27 14:06 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-27 14:06:36.972954+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-28 14:55 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-28 14:55:12.471430+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-29 15:00 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-29 15:00:18.849133+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-30 14:53 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-30 14:53:39.399442+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-10-31 14:23 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-10-31 14:23:03.106494+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-01 14:48 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-01 14:48:36.738829+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-02 17:57 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-02 17:57:05.788798+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-03 15:56 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-03 15:56:00.422024+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-04 16:00 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-04 16:00:29.785594+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-05 16:15 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.17
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-05 16:15:23.759266+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-06 15:44 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-06 15:44:59.781882+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-07 14:44 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-07 14:44:28.783665+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-08 14:50 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-08 14:50:44.191063+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-09 18:27 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-09 18:27:24.291039+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-10 16:11 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-10 16:11:56.547901+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-11 15:55 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-11 15:55:39.709377+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-12 16:38 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-12 16:38:29.834400+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-13 15:58 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-13 15:58:01.623869+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-14 14:51 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-14 14:51:18.059736+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-15 15:27 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-15 15:27:03.480566+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-16 18:03 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-16 18:03:39.381347+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-17 17:27 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-17 17:27:04.093920+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-18 17:00 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-18 17:00:09.510765+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-19 17:08 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-19 17:08:58.474704+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-20 16:46 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-20 16:46:56.954234+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-21 15:57 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-21 15:57:11.917560+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-22 15:59 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-22 15:59:58.858346+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-23 19:55 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-23 19:55:50.153163+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-24 19:24 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-24 19:24:04.594150+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-25 18:30 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-25 18:30:02.962529+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-26 18:11 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-26 18:11:57.801732+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-27 17:54 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-27 17:54:42.633863+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-28 16:40 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-28 16:40:47.689446+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-29 16:47 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-29 16:47:17.728686+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-11-30 20:54 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-11-30 20:54:57.011152+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-02 05:30 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-02 05:30:18.422957+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-03 09:55 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-03 09:55:09.304197+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-04 16:41 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-04 16:41:45.403815+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-05 16:52 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-05 16:52:48.902478+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-06 16:52 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-06 16:52:26.442668+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-07 21:30 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-07 21:30:06.685233+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-08 20:05 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-08 20:05:30.390143+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-09 23:09 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-09 23:09:57.943201+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-11 01:14 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-11 01:14:00.778237+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-12 01:15 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-12 01:15:36.473180+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-12 23:46 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-12 23:46:19.085312+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-13 23:33 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-13 23:33:31.937412+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-15 04:38 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-15 04:38:08.621911+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-16 03:31 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-16 03:31:19.320423+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-16 18:42 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-16 18:42:07.414869+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-17 14:55 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-17 14:55:35.153260+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-18 14:45 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-18 14:45:48.299433+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-19 13:54 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-19 13:54:38.289602+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-20 14:08 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-20 14:08:49.440850+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-21 17:40 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-21 17:40:06.661964+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-22 15:37 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-22 15:37:30.729823+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-23 15:35 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-23 15:35:20.897735+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-24 15:29 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-24 15:29:22.047624+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-25 15:31 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-25 15:31:04.854816+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-26 14:44 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-26 14:44:10.846398+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-27 15:08 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-27 15:08:43.602360+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-28 18:42 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-28 18:42:25.172762+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-29 16:16 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-29 16:16:55.478135+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-30 15:51 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-30 15:51:39.566526+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2026-12-31 16:03 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2026-12-31 16:03:06.485056+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2027-01-01 16:27 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2027-01-01 16:27:14.014088+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

## Chequeo del 2027-01-02 15:09 UTC
- Bugs/estilo (flake8): 1 avisos
- Seguridad (bandit): 6 hallazgos
- Vulnerabilidades de dependencias (pip-audit): 0

<details><summary>Ver detalle de flake8</summary>

```
./main.py:964:16: W292 no newline at end of file
```
</details>

<details><summary>Ver detalle de bandit</summary>

```
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
[manager]	WARNING	Test in comment: abre is not a test name or id, ignoring
[manager]	WARNING	Test in comment: el is not a test name or id, ignoring
[manager]	WARNING	Test in comment: explorador is not a test name or id, ignoring
[manager]	WARNING	Test in comment: de is not a test name or id, ignoring
[manager]	WARNING	Test in comment: archivos is not a test name or id, ignoring
[manager]	WARNING	Test in comment: no is not a test name or id, ignoring
[manager]	WARNING	Test in comment: ejecuta is not a test name or id, ignoring
[manager]	WARNING	Test in comment: input is not a test name or id, ignoring
[manager]	WARNING	Test in comment: externo is not a test name or id, ignoring
[manager]	WARNING	Test in comment: lista is not a test name or id, ignoring
[manager]	WARNING	Test in comment: fija is not a test name or id, ignoring
[manager]	WARNING	Test in comment: sin is not a test name or id, ignoring
[manager]	WARNING	Test in comment: shell is not a test name or id, ignoring
Run started:2027-01-02 15:09:47.923225+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./main.py:5:0
4	import shlex
5	import subprocess
6	import threading

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:62:18
61	            command,
62	            shell=True,
63	            cwd=cwd,
64	            stdout=subprocess.PIPE,
65	            stderr=subprocess.STDOUT,
66	            stdin=subprocess.PIPE,
67	            text=True,
68	            bufsize=1,
69	            universal_newlines=True
70	        )
71	
72	        response_index = 0
73	        output_buffer = ""

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:146:18
145	            command,
146	            shell=True,
147	            cwd=cwd,
148	            stdout=subprocess.PIPE,
149	            stderr=subprocess.PIPE,
150	            text=True,
151	            stdin=subprocess.PIPE
152	        )
153	
154	        if auto_confirm:
155	            try:

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: ./main.py:207:21
206	                f"npm view {shlex.quote(package_name)} versions --json",
207	                shell=True, capture_output=True, text=True, timeout=30
208	            )
209	            versions = json.loads(result.stdout)
210	            callback(versions[-10:] if len(versions) > 15 else versions)
211	        except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:329:17
328	    try:
329	        result = subprocess.run(shlex.split("tsc --version"), capture_output=True, text=True, timeout=15)
330	        if result.returncode == 0:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: ./main.py:339:25
338	            if success:
339	                result = subprocess.run(
340	                    shlex.split("tsc --version"), capture_output=True, text=True, timeout=15
341	                )
342	                if result.returncode == 0:

--------------------------------------------------

Code scanned:
	Total lines of code: 771
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 2

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 3
		Medium: 0
		High: 3
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 6
Files skipped (0):
```
</details>

<details><summary>Ver detalle de pip-audit</summary>

```
No requirements.txt encontrado
```
</details>

