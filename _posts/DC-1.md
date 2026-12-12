---
title: DC-1 - Vulnhub machine
author: cotes
date: 2026-12-12 10:37:00 +0700
categories:
  - Writeup
  - Vulnhub
tags:
  - writeup
  - vulnhub
---

Hello, da đây, đây là post đầu tiên của mình. Từ hôm nay, mình sẽ viết blog mỗi ngày cho đến khi mình kiếm được công việc đầu tiên. Mình đang cố gắng từng ngày để trở thành 1 pentester, có được công việc mình mong muốn. Mỗi ngày mình sẽ cố gắng viết 1 post, có thể là write up giải 1 machine trên htb, vulnhub, tryhackme, ... hoặc là nói về cái gì đấy. Mình sẽ cố gắng làm nhiều nhất có thể để tích lũy kiến thức cho bản thân mình. Và blog này sẽ là "khai bút" bằng 1 machine rất dễ, machine đầu tiên trong chuỗi series DC trên vulnhub.

## Quét địa chỉ IP

Để làm được thì lên [vulnhub.com](https://vulnhub.com) , tìm và tải máy về. Mở bằng VMware hoặc VirtualBox rồi tiến hành khai thác thôi.

Sau khi khởi chạy rồi thì tiến hành quét địa chỉ IP của máy ta vừa chạy thôi.

![](/assets/img/DC-1/ip.png)

Ở đây, ta dùng nmap để quét các host đang đang mở ở trong mạng. Ta thấy có một vài máy, tuy nhiên thì địa chỉ của máy mục tiêu là `192.168.211.130`

## Nmap scan

Sau khi xác định được địa chỉ IP rồi, dùng nmap để quét các cổng dịch vụ đang mở ở trên host đó.

![](/assets/img/DC-1/nmap.png)

Ở đây, chạy lệnh nmap dùng các cờ như `-sC` `-sV` để chạy với script mặc định và để xem các thông tin về cổng dịch vụ đang mở đế có thêm thông tin về máy mục tiêu.

Sau khi chạy thì thấy có một số cổng mở như cổng 80 cho dịch vụ web, 22 cho dịch vụ ssh.

## Web exploit

Trước hết thì hãy truy cập vào web xem có gì để khám phá không nhé.

![](/assets/img/DC-1/web.png)

Truy cập vào web thì ta thấy web đang chạy dịch vụ CMS rất phổ biến là Drupal. Đây là thông tin ta có thể tận dụng. Ta quan sát ở nmap thì cũng thấy chạy Drupal 7. 

Bây giờ, ta sẽ sử dụng một công cụ rất phổ biến, mã nguồn mở rất mạnh mẽ đó là Metasploit.

Metasploit là một nền tảng kiểm thử xâm nhập dựa trên Ruby, có cấu trúc mô-đun, cho phép bạn viết, kiểm thử và thực thi mã khai thác. Mã khai thác này có thể do bạn tự tạo hoặc lấy từ cơ sở dữ liệu chứa các lỗ hổng bảo mật mới nhất đã được phát hiện và phân loại theo mô-đun.

![](/assets/img/DC-1/meta.png)

Ta chạy lệnh msfconsole trên terminal rồi dùng lệnh search để tìm những mã khai thác cho Drupal. Ở đây ta quan sát được một số kết quả. Hãy thử dùng cái được đánh số 2 xem sao.

![](/assets/img/DC-1/setup.png)

Trước khi tấn công thì cấu hình địa chỉ IP là máy mục tiêu.

Sau đó thì chạy lệnh run hoặc exploit để tiến hành khai thác lỗ hổng.

![](/assets/img/DC-1/shell.png)

Sau khi khai thác thì ta có được 1 phiên meterpreter được mở. Chạy lệnh shell thì ta có được một phiên shell.

Sau khi có được shell, ta có thể chạy lệnh sau để ta có thể dùng shell được ổn định hơn.

```
python -c 'import pty; pty.spawn("/bin/bash")'
www-data@DC-1:/var/www$ export TERM=xterm
export TERM=xterm
www-data@DC-1:/var/www$ 

```

Ta sẽ tìm kiếm thông tin trên máy để xem ta có thế có gì để khai thác tiếp không, chẳng hạn như tìm những file thực thi được chạy vơi quyền suid, quyền cho ta có thể chạy file với owner của file đó.

![](/assets/img/DC-1/enum.png)

Ở đây ta có được 1 vài kết quả, đặc biết chú ý là câu lệnh find.

![](/assets/img/DC-1/root.png)

Sử dụng lệnh find được tạo bởi user root.

```
find . -exec /bin/sh \; -quit
```

Và boom! Chạy lệnh mở shell sh với quyền root thì ta mở được phiên shell với quyền root. Như vậy là ta đã có toàn quyền kiểm soát hệ thống.

![](/assets/img/DC-1/flag.png)

Vậy là đã hoàn thành được room này rồi. Bye!