# incomplete:
https://tryhackme.com/room/mustacchio

(edited by gpt)
original summary: https://pastebin.com/SSEKuDE1

**level:** easy (this is a lie)

hi!! so this is one of the rooms i'm marking as incomplete because it requires a bit more knowledge than i currently have, which made things a little confusing. i'll walk through what i initially discovered, what i missed, and what i learned from following a guide.

first, i ran `nmap -sV -sC -p- -T4 10.64.181.105` and found three open ports:

- **22/tcp:** OpenSSH 7.2p2
- **80/tcp:** Apache httpd 2.4.18
- **8765/tcp:** nginx 1.10.3

i started by exploring the main website on port 80 rather than the admin panel on 8765. i didn't find anything particularly interesting when running gobuster with the big.txt wordlist, except for `/custom` and potentially `/contact.html`. i also investigated the contact page for SQL injection, but didn't find anything there.

i checked the JavaScript files too, but somehow my eyes conveniently ignored the `users.bak` file. after getting nowhere, i moved over to the admin panel on port 8765 and tried SQL injection with sqlmap, which didn't get me anywhere either.

at this point, i was pretty stumped because i thought i'd already discovered everything relevant. turns out, i had completely missed `users.bak`!

after finding it, i used `cat` to read its contents, cracked the password hash, and recovered the `admin` username and password. this allowed me to log into the admin panel.

once inside, i found another interesting file called `dontforget.bak`, along with an HTML comment:

`<!-- Barry, you can now SSH in using your key!-->`

i initially wasn't sure what to do with this information. i noticed the XML format being used but didn't really understand how it interacted with the application. i even tried looking into whether XML injection could give me a reverse shell, but that wasn't the vulnerability i needed to investigate.

after going back to the guide, i discovered that the application was vulnerable to **local file inclusion (LFI)** through a very specific XML-based format. this was something i hadn't figured out independently, and i was struggling to understand how the XML functionality connected to the vulnerability.

i eventually got a little lazy and followed the rest of the guide to understand the remaining steps rather than continuing to struggle through it myself.

what i took away from this:

- don't overlook backup files! `users.bak` was something i completely missed despite inspecting the website.
- XML functionality can introduce vulnerabilities that aren't immediately obvious, especially when the application processes user-controlled XML.
- i need to get better at researching unfamiliar technologies and using documentation, google, and AI as additional resources when i'm stuck.

overall, this was a pretty interesting room, even if i didn't complete it independently. the biggest difficulty for me was understanding how the XML functionality worked and how it could be abused. i'm also starting to appreciate AI as a research tool when paired with someone who has enough technical knowledge to verify and understand its suggestions. considering how many vulnerabilities can go unnoticed, being able to research unfamiliar functionality is becoming an increasingly useful skill.

marking this one incomplete

ps: i need to start reading more techniques instead of just spamming myself with rooms