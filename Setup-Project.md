# Setup Project Hocode

# Step 1: Cài đặt Golang
Go Download
https://golang.org/dl/

Nếu bạn sử dụng hệ điều hành Windown thì có thể theo hướng dẫn sau:

https://medium.com/@duythien0914/c%C3%A0i-%C4%91%E1%BA%B7t-go-tr%C3%AAn-microsoft-windows-daeaaede4f6f
# Step 2: Cài đặt NodeJs và NPM

Bạn có thể làm theo hướng dẫn sau:

https://o7planning.org/vi/11921/huong-dan-cai-dat-nodejs-tren-windows

# Step 3: Clone Source Project

```
git clone https://github.com/duythien0912/hocode.git
```
# Step 4: Cấu trúc Project Hocode

```
hocode
.
+-- Design              // Thư mục chứa các hình ảnh và file design của project
|   +-- hocode.xd       // File AdobeXD design project Hocode
+-- hocode-runner       // Server run code online 
|   +-- docker          // Chứa cấu hình docker cho từng ngôn ngữ khác nhau
|   +-- frameworks      // Cấu hình file build mặc định của code
|   +-- lib             // Thư mục code chạy hệ thống runner
|   --- app.js          // Server NodeJs Runner
+-- hocode-server	// Source Code Server Golang API
|   +-- handler	        // Thư mục code cho từng router
|   +-- models		// Chứa các model của database
|   +-- static		// Chứa web hướng dẫn API
|   --- server.go       // File Server Golang định nghĩa các router và middleware
+-- hocode-web	        // Source Code Web React
+-- json-server         // Source Code server mockup
```


# Step 5: Cài các thư viện cần thiết
## Server:
Chạy dòng lệnh sau
```
cd hocode-server
go get
```

## Web:
```
cd hocode-web
npm install
```

# Step 6: Chạy Project
## Server
```
cd hocode-server
go build
chmod 755 ./hocode
./hocode
```

## Web
```
cd hocode-web
npm run start
```

# Step 7: Deploy Project

Bạn có thể chỉnh sủa lại server đã connect tại file deploy.sh và chạy

```
chmod 755 ./deploy.sh
./deploy.sh
```

