# **Cài đặt elasticsearch.**
Tham khảo tại: https://www.elastic.co/guide/en/elasticsearch/reference/current/rpm.html
```
sudo yum install java-1.8.0-openjdk
rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
cat > "/etc/yum.repos.d/elasticsearch.repo" <<END
[elasticsearch-6.x]
name=Elasticsearch repository for 6.x packages
baseurl=https://artifacts.elastic.co/packages/6.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
END

sudo yum install elasticsearch -y 
```
Sửa file: /etc/elasticsearch/elasticsearch.yml, chú ý thay 10.0.0.140 bằng IP của server cài elasticsearch
```
sed -i 's/#network.host: 192.168.0.1/network.host: 10.0.0.140/g' /etc/elasticsearch/elasticsearch.yml
sed -i 's/#cluster.name: my-application/cluster.name: NukeViet/g' /etc/elasticsearch/elasticsearch.yml  
sed -i 's/#node.name: node-1/node.name: node-1/g' /etc/elasticsearch/elasticsearch.yml 
```

Nếu cài đặt single-node thêm dòng sau vào file  /etc/elasticsearch/elasticsearch.yml 
```
discovery.type: single-node
```

Các cấu hình khác tham khảo tại: https://github.com/vuthao/elasticsearch-analysis-vietnamese/wiki/file/elasticsearchcentos7.pdf

Running
```
sudo service elasticsearch start
sudo systemctl enable elasticsearch 
```
To test that the Elasticsearch daemon is up and running, try sending an HTTP GET request on port 9200.
```
curl http://10.0.0.140:9200
```
Nếu test báo lỗi: Failed connect to 10.0.0.140:9200; Connection refused thì cần mởi firewall
```
firewall-cmd --permanent --new-zone=elasticsearch
firewall-cmd --permanent --zone=elasticsearch --add-port=9200/tcp
firewall-cmd --permanent --zone=elasticsearch --add-source=10.0.0.99
firewall-cmd --reload
```
Chú ý thay 10.0.0.99 IP của máy truy cập

# **Các phần mềm hỗ trợ TEST và truy vấn ElasticSearch**
1. Sử dụng addon Chrome, Firefox ElasticSearch Head
2. Sử dụng Plugin ElasticSearch Head cho Elasticsearch 2.x
3. Sử dụng CURL
4. Các phần mềm để Test Web Api REST clients


# **Sử dụng Elaticsearch với PHP**
- Ở đây mình sử dụng Elaticsearch với NukeViet 4 để thay thế cho MySQL không đáp ứng được
- Thư viện được sử dụng từ chính Elatic cung cấp luôn nhé, thư viện để kết nối được phát triển cho nhiều ngôn ngữ lắm: PHP, Javascrip, C#, Python, Java... ([https://www.elastic.co/guide/en/elasticsearch/client/index.html](https://www.elastic.co/guide/en/elasticsearch/client/index.html))

**Cài đặt Elaticsearch cho PHP thông qua composer**
Cách 1: Sử dụng composer để cài đặt thư viện
```
composer require elasticsearch/elasticsearch
#Hoặc composer require elasticsearch/elasticsearch:v6.0
```
Để xóa dùng lệnh 
```
composer remove elasticsearch/elasticsearch
```
Cách 2: Chèn câu này vô file `composer.json` sau đó chạy câu lệnh `composer update` để cài đặt thư viện ([https://www.elastic.co/guide/en/elasticsearch/client/php-api/current/_installation_2.html](https://www.elastic.co/guide/en/elasticsearch/client/php-api/current/_installation_2.html)). 
```
"require": {
        "elasticsearch/elasticsearch": "~6.0"
    }
```

**Cấu hình kết nối**
- Cấu hình kết nối với Elaticsearch [https://www.elastic.co/guide/en/elasticsearch/client/php-api/current/_configuration.html](https://www.elastic.co/guide/en/elasticsearch/client/php-api/current/_configuration.html)
```php
$client = Elasticsearch\ClientBuilder::create()
    ->setHosts(["localhost:9200"])
    ->setRetries(0)
    ->build();
```
- Trong đó thì `["localhost:9200"]` là địa chỉ và port của thằng Elaticseach đang chạy.

# **Thêm, xóa, sửa dữ liệu trên Elaticsearch trong PHP**

**Tạo index mới cho document (Tạo database)**
- Index trong Elaticsearch [https://www.elastic.co/guide/en/elasticsearch/client/php-api/current/_index_management_operations.html](https://www.elastic.co/guide/en/elasticsearch/client/php-api/current/_index_management_operations.html)
```php
$client = ClientBuilder::create()->build();
$params = [
    'index' => 'my_index'
];

// Create the index
$response = $client->indices()->create($params);
```

**Xóa index đã tạo (Xóa database)**
```php
$params = ['index' => 'my_index'];
$response = $client->indices()->delete($params);
```

**Lập chỉ mục cho dữ liệu mới (Thêm dữ liệu vào table)**
- Hiện tại, từ phiên bản `6.0` trở đi, mỗi `index` chỉ có 1 `type` duy nhất, có thể xem chi tiết tại [https://www.elastic.co/guide/en/elasticsearch/reference/6.0/removal-of-types.html](https://www.elastic.co/guide/en/elasticsearch/reference/6.0/removal-of-types.html)
```php
$params = [
    'index' => 'my_index',
    'type' => 'my_type',
    'id' => 'my_id',
    'body' => [ 'testField' => 'abc']
];

// Document will be indexed to my_index/my_type/my_id
$response = $client->index($params);
```
- Trong đó
1. `'index' => 'my_index'` là nơi chứa dữ liệu
2. `type` có thể hiểu đơn giản là `table` trong cơ sỡ dữ liệu quan hệ
3. `id` là khóa của dữ liệu, nếu không set trường `id` này thì hệ thống sẽ tự tạo khóa ( ví dụ như: `"_id": "NLHy0WQBltn1FU-xKNL-",`), còn nếu khóa trùng thì dữ liệu sẽ được ghi đè lên dữ liệu cũ.
4. `body` là phần nội dung của dữ liệu.
- Chúng ta có thể `indexing` một dữ liệu đơn hoặc một mãng dữ liệu `bulk` ví dụ như sau:
```php
for($i = 0; $i < 100; $i++) {
    $params['body'][] = [
        'index' => [
            '_index' => 'my_index',
            '_type' => 'my_type',
        ]
    ];

    $params['body'][] = [
        'my_field' => 'my_value',
        'second_field' => 'some more values'
    ];
}

$responses = $client->bulk($params);
```
**Cập nhật một `document` `Updating document` (Update trong table)**
- Có thể cập nhật các trường dữ liệu có sẵn hoặc thêm vào các trường dữ liệu mới.
```php
$params = [
    'index' => 'my_index',
    'type' => 'my_type',
    'id' => 'my_id',
    'body' => [
        'doc' => [
            'new_field' => 'abc'
        ]
    ]
];

// Update doc at /my_index/my_type/my_id
$response = $client->update($params);
```

**Delete một `document`**
- Có thể `delete` một document bằng trường `id`
```php
$params = [
    'index' => 'my_index',
    'type' => 'my_type',
    'id' => 'my_id'
];

// Delete doc at /my_index/my_type/my_id
$response = $client->delete($params);
```

# **`Search` tính năng quang trọng nhất Elaticsearch**
- Elaticsearch cung cấp một ngôn ngữ truy vấn dữ liệu ` DSL (Domain Specific Language)` dưới dạng cấu trúc cấu trúc `JSON`

**`Select *` trong Elaticsearch**
```php
$params = [
    'index' => 'my_index',
    'type' => 'my_type',
    'body' => [
        'query' => [
            'match_all' => (object)[]
        ]
    ]
];

$results = $client->search($params);
```
**Tìm kiếm khớp với một trường trong dữ liệu**
```php
$params = [
    'index' => 'my_index',
    'type' => 'my_type',
    'body' => [
        'query' => [
            'match' => [
                'testField' => 'abc'
            ]
        ]
    ]
];

$results = $client->search($params);
```
# **Ngôn ngữ truy vấn DSL**

[https://www.elastic.co/guide/en/elasticsearch/reference/6.3/full-text-queries.html](https://www.elastic.co/guide/en/elasticsearch/reference/6.3/full-text-queries.html)

## **Full text queries**

**`match` query**
- Sẽ lấy những dữ liệu giống như trong từ khóa search, hiểu một cách đơn giản thì `match`giống với `where` trong SQL truyền thống
```php
$params = [
    'index' => 'my_index',
    'type' => 'my_type',
    'body' => [
        'query' => [
            'match' => [
                'testField' => 'abc'
            ]
        ]
    ]
];

$results = $client->search($params);
```

**`match_phrase` query**

**`match_phrase_prefix` query**

**`multi_match` query**

**`common` query**

**`query_string` query**

**`simple_query_string` query**

Tham khảo từ: https://github.com/TranPhanAnTruong/WriteBooks/wiki/Elasticsearch-6.x
