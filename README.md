{
  "hardware_id": 1,
  "username": "admin",
  "password": "Pxx@123098.",
  "wifi": {
    "ssid1": "Pegasus 5G",
    "password1": "Pxx@123098.",
    "ssid2": "Pegasus",
    "password2": "Pxx@123098.",
    "connect_timeout": 20
  },
  "api": {
    "poster_token": "",
    "poster_api_url": "https://myeposter.com/api/v1/fzez5pjren/eposter-list",
    "event_api_url": "",
    "event_api_token": "",
    "timezone": "",
    "request_timeout": 15,
    "max_media_size_mb": 512
  },
  "display": {
    "cache_refresh": 60,
    "rotation_degree": 90,
    "screen_number": 1,
    "Auto_Scroll": 5,
    "Mode": "Time",
    "info_page_seconds": 11,
    "video_hwdec": "auto",
    "video_profile": "default",
    "video_audio": true
  },
  "presenter_remote": {
    "enabled": true,
    "port": "/dev/ttyS6",
    "queue_size": 64,
    "pointer_speed": 1.0
  }
}



systemctl status eposter-display.service --no-pager -l
sudo journalctl -b -u eposter-display.service -n 40 --no-pager
