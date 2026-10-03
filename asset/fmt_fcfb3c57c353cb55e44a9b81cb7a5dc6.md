
### 将 API 与自定义 GPT 操作集成

配置自定义 GPT 以调用你的经过认证的 API 是最后一步。使用 `LocalTunnel` 公开 API 并链接 OpenAPI 模式，使 GPT 能够调用该服务，创建一个可以安全响应用户请求的功能性操作。

这三个组件——`FastAPI` 设置、OpenAPI 模式定义和 GPT 操作配置——代表了一个基础流程，可以扩展以构建更复杂、更安全和更个性化的自定义 GPT 交互。此处说明的服务级认证可作为模板，为任何自定义 GPT 操作添加必要的安全性，确保其满足访问控制要求并符合安全 API 开发的最佳实践。

## 49. OAuth hello world 操作

本食谱演示了使用 OAuth 进行身份验证来设置 *Hello World* 操作的安全方法。OAuth 是一种广泛使用的基于令牌的访问控制标准，适用于需要更强大安全机制的 API。为简单起见，我们将在本示例中使用 OAuth2 密码流，其中客户端使用用户名和密码进行身份验证，并接收令牌以访问受保护的端点。

遵循早期食谱中介绍的三步流程，我们将：

1. **使用 OAuth2 设置 FastAPI 代码：** 首先编写一个支持 OAuth2 基于令牌身份验证的 `FastAPI` 应用程序。在这里，我们将配置 API 在授予对受保护路由的访问权限之前验证令牌。

2. **定义 OpenAPI 模式：** 接下来，我们将创建一个描述 API 的 OAuth 要求的 OpenAPI 模式。此模式将用于配置自定义 GPT 操作。

3. **与自定义 GPT 操作集成：** 最后，我们将 API 与自定义 GPT 操作集成，允许 GPT 与受 OAuth 保护的 `FastAPI` 应用程序交互。

在本食谱结束时，你将了解如何为自定义 GPT 操作配置基于 OAuth 的身份验证，这是保护与 GPT 模型交互的敏感 API 的关键能力。

## 步骤 1，FastAPI 代码

在此步骤中，我们将构建一个 OAuth2 保护的 `FastAPI` 应用程序，其中包括用于 *Hello World* 端点的基于令牌的身份验证。OAuth2 是一种允许安全基于令牌授权的协议，通常在授予第三方服务访问 API 时使用。在本示例中，我们将设置一个基本的 OAuth2 密码流，用户使用用户名和密码进行身份验证以接收访问令牌。

此步骤包含大量说明和代码。为了帮助你更好地理解，它被分解为以下小块：

1. **安装依赖项：** 我们首先安装 `FastAPI`、密码哈希和 JWT 处理所需的库，这些库对于设置 OAuth2 身份验证至关重要。

2. **定义模型和配置：** 接下来，我们定义基本模型来管理令牌，并设置 OAuth2 配置，如密钥、算法和令牌过期时间，确保安全的 API 设置。

3. **实现密码哈希和验证：** 为了安全地存储用户凭据，我们设置密码哈希并创建函数在身份验证期间验证密码。

4. **用户身份验证功能：** 这些功能根据数据库检查凭据并帮助验证用户身份，为安全的令牌生成奠定基础。

5. **创建访问令牌：** 我们编写一个函数来生成访问令牌，用户需要这些令牌才能访问 API 中的受保护端点。

6. **验证令牌：** 此功能检查令牌的有效性，确保只有经过身份验证的用户才能与 API 交互。

7. **设置端点：** 最后，我们创建一个用于令牌请求的登录端点和一个需要有效身份验证才能访问的受保护 *Hello World* 端点。

分解这些步骤应能提供更清晰的代码路径，使其更容易理解每个函数及其在为你的自定义 GPT 操作设置 OAuth2 保护的 API 中的作用。

其他一些功能包括：

- **安装依赖项：** 首先，安装包括 `FastAPI`、密码哈希和 JWT 处理在内的包，这些对于设置 OAuth2 身份验证至关重要：

  `$ pip install fastapi[all] python-jose[cryptography] passlib[bcrypt]`

- **定义模型和配置：** 现在，我们定义基本模型来管理令牌，并设置 OAuth2 配置，如密钥、算法和令牌过期时间，确保安全的 API 设置：

```python
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer,
OAuth2PasswordRequestForm
from jose import JWTError, jwt
from passlib.context import CryptContext
from pydantic import BaseModel
from datetime import datetime, timedelta
from typing import Optional
# to be replaced with a database or more secure solution
fake_users_db = {
    "user1": {
        "username": "user1",
        "hashed_password": "$2b$12$K4J/...",
    }
}
class Token(BaseModel):
    access_token: str
    token_type: str
class TokenData(BaseModel):
    username: Optional[str] = None
# OAuth2 config
SECRET_KEY = "secret-key"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30
```

- **设置密码哈希和验证：** 为确保安全存储，我们使用 `passlib` 对用户密码进行哈希处理。一个辅助函数根据存储的哈希值验证密码：

```python
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
def verify_password(plain_password, hashed_password):
    return pwd_context.verify(plain_password, hashed_password)
```

### 49.1.4 创建用户身份验证逻辑

定义函数以在数据库中查找用户并对其进行身份验证。`authenticate_user` 函数验证用户名-密码配对正确：

```python
def get_user(db, username: str):
    if username in db:
        user_dict = db[username]
        return user_dict
```

```python
def authenticate_user(fake_db, username: str, password: str):
    user = get_user(fake_db, username)
    if not user:
        return False
    if not verify_password(password, user['hashed_password']):
        return False
    return user
```

- **生成访问令牌：** 为了保护端点，我们将生成一个用户需要用来访问受保护路由的访问令牌。此函数创建一个带有过期时间的 JWT 令牌：

```python
def create_access_token(data: dict, expires_delta: Optional[timedelta] = None):
    to_encode = data.copy()
    if expires_delta:
        expire = datetime.utcnow() + expires_delta
    else:
        expire = datetime.utcnow() + timedelta(minutes=15)
    to_encode.update({"exp": expire})
    encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
    return encoded_jwt
```

- **实现 OAuth2 依赖以从令牌中提取用户：** 函数 `get_current_user` 将用于在每次访问受保护端点时验证令牌的有效性：

```python
async def get_current_user(token: str = Depends(oauth2_scheme)):
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username: str = payload.get("sub")
        if username is None:
            raise credentials_exception
        token_data = TokenData(username=username)
    except JWTError:
        raise credentials_exception
    user = get_user(fake_users_db, username=token_data.username)
    if user is None:
        raise credentials_exception
    return user
```

- **定义登录和受保护的 Hello World 端点：** 最后，我们定义两个 API 端点。`/token` 端点允许用户请求访问令牌，而需要令牌的 `/hello` 端点在用户通过身份验证后返回 *Hello World*：

```python
app = FastAPI()
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.post("/token", response_model=Token)
async def login_for_access_token(form_data: OAuth2PasswordRequestForm = Depends()):
    user = authenticate_user(fake_users_db, form_data.username, form_data.password)
    if not user:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect username or password",
            headers={"WWW-Authenticate": "Bearer"},
        )
    access_token_expires = timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    access_token = create_access_token(
        data={"sub": user['username']},
        expires_delta=access_token_expires
    )
    return {"access_token": access_token, "token_type": "bearer"}

@app.get("/hello")
async def read_hello_world(current_user: str = Depends(get_current_user)):
    return {"message": "Hello World"}
```

## 步骤 2，OpenAPI 模式

按照上一步设置好 `FastAPI` 应用程序后，你就拥有了一个受 OAuth2 保护的 API，它会颁发令牌并将访问权限限制在仅认证用户。现在，你将创建用于与 GPT 集成的 OpenAPI 模式。此模式通过定义 GPT 将用于与你的服务交互的特定端点和身份验证机制，提供了将 `FastAPI` 应用程序与 GPT 集成所需的结构。

```yaml
openapi: 3.0.0
info:
  title: OAuthHelloWorldAPI
  version: 1.0.0
servers:
  - url: https://your-localtunnel-url.localtunnel.me
    description: LocalTunnel development server
paths:
  /hello:
    get:
      operationId: getHelloWorld
      summary: Returns a 'Hello World' message, requires OAuth token
      security:
        - bearerAuth: []
      responses:
        '200':
          description: A simple hello message
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
```

此模式作为蓝图，允许 GPT 理解如何安全地访问受令牌保护的 *Hello World* 端点。

## 步骤 3，与自定义 GPT 集成

在步骤 1 和 2 中定义了 `FastAPI` 设置和 OpenAPI 模式后，你已准备好最后一步——创建一个自定义 GPT 操作。此步骤遵循之前食谱中的熟悉模式，确保你的 GPT 可以安全地访问受 OAuth 保护的 *Hello World* 端点：

1. **在本地运行 FastAPI 应用程序**：启动你的 `FastAPI` 应用程序，确保它已启动并准备好处理请求。

2. **使用 LocalTunnel 公开 API**：使用 `LocalTunnel` 创建一个公共的 HTTPS URL，允许 GPT 与你的本地 API 端点进行交互。

3. **使用 OpenAPI 模式配置 GPT 操作**：在你的自定义 GPT 配置中，使用 OpenAPI 模式来定义操作。此模式将指导 GPT 如何访问和与 API 端点交互，确保正确处理 OAuth 令牌要求。

遵循这些步骤，你的自定义 GPT 操作将能够安全地连接并与 `FastAPI` 服务交互，提供了一种通过经过身份验证的 API 调用来扩展 GPT 功能的简化且安全的方式。

## 总结

这个食谱展示了一个简单但强大的示例，演示了如何将 `FastAPI` 与 OAuth 身份验证集成，展示了如何将自定义 GPT 操作安全地连接到外部 API。虽然这里涉及更多代码，主要是在 `FastAPI` 和 OAuth 方面，而不是 OpenAI 或 GPT 本身，但这仍然是一个直接的实现。

在实际应用中，特别是在企业端，你可能会遇到额外的复杂性，例如处理多个 OAuth 提供者、管理令牌生命周期以及实施更细粒度的访问控制。然而，创建自定义 GPT 操作的基础模式保持一致。要充分利用 GPT，通常不仅需要理解 GPT 本身，还需要处理将其与其他技术连接的复杂性，尤其是在处理安全或复杂系统时。这个食谱是将 GPT 与更广泛生态系统集成的基石。

## 50. 使用 GitHub 身份验证的 Hello World 操作

这个食谱演示了如何使用 GitHub 作为 OAuth 服务提供者来设置一个 *Hello World* 操作，遵循与之前食谱相同的三步集成模式。

通过利用 GitHub 的 OAuth 系统，我们允许用户使用其 GitHub 凭据进行身份验证，并以比之前示例更少的代码安全高效地处理令牌管理。这是因为大部分 OAuth 流程被委托给了 GitHub，这是简化身份验证流程的常用策略。虽然我们为了方便选择了 GitHub，但根据你的应用程序需求和用户偏好，也可以使用其他 OAuth 提供者（如 Google、Microsoft 或 Facebook）进行类似的设置。

我们的三步流程如下：

1. **准备工作**：在 GitHub 上注册一个新的 OAuth 应用程序，安装依赖项，并收集必要的客户端凭据。

2. **FastAPI 代码**：编写一个 `FastAPI` 应用程序，处理用户重定向到 GitHub 的授权页面，处理 OAuth 回调，并使用 GitHub 身份验证保护一个端点。

3. **OpenAPI 模式**：定义 OpenAPI 模式以指导自定义 GPT 配置。

4. **与自定义 GPT 集成**：通过运行 `FastAPI` 服务器、使用 `LocalTunnel` 公开它，并使用 OpenAPI 模式配置操作，将 API 链接到自定义 GPT 操作，以实现无缝交互。

在本食谱结束时，你将拥有一个安全且直接的方法，将经过 GitHub 身份验证的用户连接到自定义 GPT 操作。

## 步骤 1，准备工作

准备工作包括：

1. **在 GitHub 上注册一个新的 OAuth 应用程序：**

   a. 转到你的 GitHub 设置。

   b. 导航到 **Developer settings** | **OAuth Apps**。

   c. 点击 **New OAuth App**。

   d. 填写应用程序名称、主页 URL 和描述。
