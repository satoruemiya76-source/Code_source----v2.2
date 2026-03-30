# Code_source----v2.2
Clone a website 

commands : 


    pkg upgrade && pkg update
                                         
  
    cd /sdcard/Download



    wget --mirror --page-requisites --html-extension --convert-links --no-parent --wait=2 --random-wait --limit-rate=200K --user-agent="Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36" https://your-site.com/



    zip -r movieapi_complet.zip https://your-site.com/



    cat > scan_routes.sh << 'EOF'
    #!/bin/bash
    SITE="https://your-site.com/"
    for file in index.php config.php index.js  server.js .env .git/config robots.txt sitemap.xml admin.php api.php; do
    status=$(curl -s -o /dev/null -w "%{http_code}" "$SITE/$file")
    echo "$file: $status"
    done
    EOF



    chmod +x scan_routes.sh



    ./scan_routes.sh





    cd /sdcard/Download




    wget --mirror --convert-links --adjust-extension --page-requisites --no-parent --domains=your-site.com --reject=pdf,zip,exe --reject-regex="(facebook|twitter|google|ads)" --random-wait --wait=1 --limit-rate=500k --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36" --directory-prefix=mobieapi_mirror --timestamping --no-check-certificate https://your-site.com



    zip -r your_site_complet_$(date +%Y%m%d).zip site_others_mirror/



    du -sh your_site_complet_*.zip

