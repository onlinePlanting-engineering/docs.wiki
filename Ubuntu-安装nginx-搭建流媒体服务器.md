wget http://nginx.org/download/nginx-1.9.9.tar.gz

git clone https://github.com/arut/nginx-rtmp-module.git

./configure --with-http_ssl_module --add-module=../nginx-rtmp-module

make

sudo make install

步骤三会出错： ./configure: error: the HTTP rewrite module requires the PCRE library. You can either disable the module by using --without-http_rewrite_module option, or install the PCRE library into the system, or build the PCRE library statically from the source with nginx by using --with-pcre= option.

所需要做的是，安装pcre依赖库： sudo apt-get update sudo apt-get install libpcre3 libpcre3-dev

你可能还需要安装 sudo apt-get install openssl libssl-dev

启动： 安装完毕后用/usr/local/nigix/sbin/ 启动nginx #sudo ./nginx

最后访问： http://9.191.92.179/

配置RTMP:

现在/usr/local/nginx/conf下面找到文件nginx.conf
在http节点后面加上rtmp配置：

rtmp { server { listen 1935; application rtmplive { live on; record off; } application vod { play /home/alex/video; } application live{ live on; } } }

重启nginx server sudo ./nginx -s reload
http { include mime.types; default_type application/octet-stream; sendfile on; keepalive_timeout 65; server { listen 80; server_name localhost;

location /stat {
        rtmp_stat all;
    rtmp_stat_stylesheet stat.xsl;
}

location /stat.xsl {
    root /usr/local/nginx/nginx-rtmp-module/;
}

    location / {
        root   html;
        index  index.html index.htm;
    }

    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   html;
    }
}
}

开始尝试做推流：

ffmpeg -re -i /Users/ibm/Documents/PersonalProject/video/Bernhardt_Furniture_receives_a-7.mp4 -vcodec libx264 -acodec aac -strict -2 -f flv rtmp://9.191.92.179:1935/rtmplive/room

