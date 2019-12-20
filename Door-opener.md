The installed SIP-Client can be used as well to trigger the door opener (Türöffner).
My door opener can be called. After approx. 5 Seconds the door station picks up the phone. Now you can send "#9" to trigger the relais. Voila the door is open.

Here the HomeMatic Script:

`string stdout; string stderr;`

`system.Exec ("echo -ne 'm\nsip:**614@fritz.box\n' | /usr/local/etc/config/addons/www/phonemuter/dtach -p /tmp/foozle", &stdout, &stderr);`

`system.Exec ("sleep 5", &stdout, &stderr);`

`system.Exec ("echo -ne '#\n#9\n' | /usr/local/etc/config/addons/www/phonemuter/dtach -p /tmp/foozle", &stdout, &stderr);`

`system.Exec ("sleep 1", &stdout, &stderr);`

`system.Exec ("echo -ne 'h\n' | /usr/local/etc/config/addons/www/phonemuter/dtach -p /tmp/foozle", &stdout, &stderr);`
`WriteLine("Türöffner betätigt");`

