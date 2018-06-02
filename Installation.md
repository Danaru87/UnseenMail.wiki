# Dependencies
- Polybar
- Python 3
- FontAwesome V4 (see your Distribution font configuration)
- python Gmail APIs library (if you want to use Gmail APIs instead of IMAP for your Google accounts):
    	
    	
        pip install --upgrade google-api-python-client

# Install

1 - Clone this repo

2 - install all dependencies 

3 - Add following to your polybar configuration file


	  [module/unread_mail]
	  type = custom/script
	  
	  label-font = 2
	  format-underline = #f50a4d
	  click-left=  thunderbird & ; you can set your own client
	  format = <label>
	  exec = python path/to/python/script/UnseenMail.py
	  interval = 100