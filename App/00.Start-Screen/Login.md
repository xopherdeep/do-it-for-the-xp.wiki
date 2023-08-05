[[Login]]
======

---------------
/home/xopher/www/vi/muuvlabs/24go-server/README.md
```mermaid
flowchart TD
  A[Click Start XP] --> B{New User?}
  B -- No ----> E[Login]    
  B -- Yes --> C[Create Account]
  C --> D[Onboard User]
  D --> E
  

```

Username OR Email

Password

[[Switch Profile]]
  


```
for git in "24go-client" "24go-server" "club_create_reservation_consumer" "ffmpeg-encode" "gx_class_delete_reservation_consumer" "gx_waitlist_update_consumer" "24go-pushpin" "audio-snippets" "club_delete_reservation_consumer" "ffmpeg-saas" "gx_class_create_reservation_consumer" "gx_waitlist_create_consumer" "k8s-metrics"; do git clone git@bitbucket.org:yourtrainer/${git}; done 
```