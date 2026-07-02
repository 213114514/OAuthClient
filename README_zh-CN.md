# ** Capital One 构建此项目旨在帮助我们的工程师以及社区用户。我们已无法完全支持该项目。我们已于 2019 年 7 月 9 日将该项目归档，此后它将以只读状态提供。欢迎 Fork 该项目并维护您自己的版本。 **

[![License](https://img.shields.io/badge/license-Apache%202-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)

**中文版本** | [English](README.md)

# Java Auth Client Library

# 目录

1. [链接](#links)
2. [概述](#overview)
   1. [获取 OAuth Token](#obtaining-the-oauth-token)
   2. [维护 OAuth Token 生命周期](#maintaining-oauth-token-lifecycle)
3. [示例用法](#example-usage)
4. [贡献者](#contributors)
5. [版权](#copyright)

## 概述
支持 OAuth 认证并提供接口以添加更多认证方法。

从概念上讲，该库分为两部分：
1. 获取 OAuth Token
2. 维护 OAuth Token 生命周期

### 获取 OAuth Token
`OAuthClientCredentials` 是获取 Token 的基础。它包含请求应用的客户端信息，包括：
1. `grantType`（请求的授权类型）
2. `clientId`（您的应用 ID）
3. `clientSecret`（您的应用密钥）

该类还包含其他信息，例如授权服务器的 URL（`authURI`）和用于匹配需要授权的客户端 URI 的正则表达式模式（`clientURIRegex`）。

假设您有两个 URI — 一个是 http://awesomeserver.com/hello，另一个是 http://coolserver.com/hello。如果这两个 URI 都需要来自同一服务器的授权，并且可以使用同一组客户端凭据完成该授权，那么您只需要一个 `OAuthClientCredentials` 类实例，但 `clientURIRegex` 中的正则表达式需要能够匹配这两个 URI。然而，如果这两个 URI 需要不同的客户端凭据集或不同的授权服务器（或两者都不同），那么您需要两个独立的实例。

一旦您拥有一个或多个 `OAuthClientCredentials` 类实例，创建一个类型为 `OAuthClientCredentials` 的 `ClientCredentialsProvider` 类实例。该类至少需要一个 `OAuthClientCredentials` 实例，因此需要在构造函数中传入。

`ClientCredentialsProvider` 顾名思义，根据请求提供凭据。当使用 URI 调用 `getClientCredentialsFor` 时，它会遍历其所有 `OAuthClientCredentials` 对象，并对给定的 URI 运行 `clientURIRegex` 匹配。它返回第一个匹配该 URI 的 `OAuthClientCredentials`。

一旦您拥有一个可用的 `ClientCredentialsProvider` 实例，创建一个 `OAuthTokenService` 实例。构造函数需要以下参数：
1. `httpConnectionFactory`（生成 HTTP 连接的工厂）
2. `httpConnectionConfig`（HTTP 连接的配置，包括 sslProtocol，默认为 TLSv1.2）
3. `prefetchPoolSize`（预取池的大小 — 稍后会详细介绍）
4. `oAuthClientCredentialsProvider`（您的 OAuthClientCredentials 提供者实例）

首次请求 Token 时（使用 `obtainTokenFor`），该服务直接返回 `OAuthToken` 对象作为 `Token`。

### 维护 OAuth Token 生命周期
`Token` 对象在首次返回时立即被缓存。当下一次请求到来时，如果 Token 尚未过期，它直接返回缓存的 Token。

然而，如果 Token 在过期前还剩一定时间（由 `prefetchTimeout` 定义），Token 服务会启动一个预取任务，异步更新 Token。在此期间到达的所有请求都使用已缓存且即将过期的 Token。一旦异步任务返回有效的 Token，当前 Token 将被该 Token 替换，然后返回给所有后续请求。

如果请求速度变慢，`OAuthTokenService` 没有机会异步更新 Token，它会阻塞当前请求线程并同步获取 Token（然后将其缓存）。

## 示例用法
在您的 gradle 文件中包含以下内容。确保将 $version 替换为您要使用的库版本。
```groovy
dependencies {
    compile 'com.capitalone.util:c1-oauth-client-java:$version'
}
```

以下是使用该库的示例客户端应用：
```java
package com.capitalone.auth.example;

import com.capitalone.auth.ClientCredentialsProvider;
import com.capitalone.auth.TokenService;
import com.capitalone.auth.oauth.factory.HttpConnectionConfig;
import com.capitalone.auth.oauth.factory.HttpConnectionFactory;
import com.capitalone.auth.oauth.factory.HttpConnectionFactoryImpl;
import com.capitalone.auth.oauth.framework.OAuthClientCredentials;
import com.capitalone.auth.oauth.framework.OAuthClientCredentialsProvider;
import com.capitalone.auth.oauth.service.ClientSecretException;
import com.capitalone.auth.oauth.service.ClientSecretService;
import com.capitalone.auth.oauth.service.OAuthToken;
import com.capitalone.auth.oauth.service.OAuthTokenService;

import java.io.IOException;
import java.net.URI;
import java.net.URISyntaxException;
import java.util.concurrent.locks.ReentrantLock;

public class ExampleClient {

    private final TokenService oAuthTokenService;

    public static void main(String[] args) {
        ExampleClient client = new ExampleClient();
        client.makeRequest();
    }

    public ExampleClient() {
        URI authServerURI = null;

        try {
            authServerURI = new URI("https://myoauthserver.com/oauth/oauth20/token");
        } catch (URISyntaxException e) {
            e.printStackTrace();
        }

        OAuthClientCredentials builtClientCredentials = OAuthClientCredentials.newBuilder()
                .clientId("my_client_id")
                .clientSecret("my_client_secret")
                .clientSecretEncryptionKey(null)
                .clientURIRegex(".*")
                .grantType("client_credentials")
                .authServerURI(authServerURI)
                .build();

        ClientCredentialsProvider<OAuthClientCredentials> clientCredentialsProvider = new OAuthClientCredentialsProvider(builtClientCredentials);

        ClientSecretService clientSecretService = new DummyClientSecretService();

        HttpConnectionFactory httpConnectionFactory = new HttpConnectionFactoryImpl(new ReentrantLock());

        HttpConnectionConfig httpConnectionConfig = HttpConnectionConfig.newBuilder()
                .httpConnectionTimeout(60000)
                .httpSocketTimeout(40000)
                .maxHttpConnections(20)
                .sslProtocol("TLSv1.2")
                .build();

        oAuthTokenService = new OAuthTokenService(httpConnectionFactory, httpConnectionConfig, 20, 10, clientCredentialsProvider, clientSecretService);
    }

    public void makeRequest() {
        try {
            OAuthToken token = (OAuthToken) oAuthTokenService.obtainTokenFor(new URI("https://myoauthserver.com/partners/sparkpost/transmissions"));
            System.out.println(token.getValue());
        } catch (IOException | URISyntaxException e) {
            e.printStackTrace();
        }
    }

    private class DummyClientSecretService implements ClientSecretService {
        @Override
        public String obtainClientSecret(OAuthClientCredentials clientCredentials) throws ClientSecretException {
            if (null == clientCredentials.getClientSecretEncryptionKey()) {
                return clientCredentials.getClientSecret();
            } else {
                return decryptSecret(clientCredentials.getClientSecretEncryptionKey(), clientCredentials.getClientSecret());
            }
        }

        private String decryptSecret(String encryptionKey, String encryptedClientSecret) {
            return "abc1";
        }
    }
}
```

## 依赖项
| 库 | 版本 | 许可证 |
| ---------------------------------------------- | ------- | -------------------- |
| commons-io:commons-io | 2.4 | Apache 2.0 |
| org.apache.httpcomponents:httpclient | 4.5.2 | Apache 2.0 |
| com.fasterxml.jackson.core:jackson-databind | 2.3.4 | Apache 2.0 |
| commons-lang:commons-lang | 2.6 | Apache 2.0 |
| junit:junit | 4.11 | CAPL 1.0, CPL 1.0 |
| org.mockito:mockito-core | 1.10.19 | MIT |
| org.hamcrest:hamcrest-all | 1.3 | BSD 2-clause |


## 贡献者
我们欢迎您对 Capital One 的开源项目（"项目"）感兴趣。项目的任何贡献者都必须接受并签署 CLA，表示同意许可条款。除了本 CLA 授予 Capital One 和 Capital One 分发软件的接收者的许可外，您保留对您贡献的所有权利、所有权和利益；本 CLA 不影响您将自己的贡献用于任何其他目的的权利。

##### [CLA 链接](https://docs.google.com/forms/d/19LpBBjykHPox18vrZvBbZUcK6gQTj7qv1O5hCduAZFU/viewform)
##### [公司协议链接](https://docs.google.com/forms/d/e/1FAIpQLSeAbobIPLCVZD_ccgtMWBDAcN68oqbAJBQyDTSAQ1AkYuCp_g/viewform?usp=send_form)
本项目遵循 [开源行为准则][code-of-conduct]。参与即表示您同意遵守此准则。

[code-of-conduct]: https://developer.capitalone.com/single/code-of-conduct/