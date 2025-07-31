Swagger UI / 浏览器 (Swagger UI / Browser)：这是 Swashbuckle.AspNetCore 的一部分，是一个基于 Web 的用户界面。它会读取 OpenAPI JSON 文件，并将其渲染成一个漂亮、交互式的网页。用户可以通过这个 UI 查看 API 文档，更重要的是，可以直接在 UI 中填写参数并发送真实的 HTTP 请求来测试 API。
<img width="1209" height="764" alt="2025-07-31-swagger" src="https://github.com/user-attachments/assets/b8401a62-da1b-46eb-b567-4a38db951358" />

**探索 Swagger UI:**

您会看到您的 Products 控制器及其所有端点 (GET, POST, PUT, DELETE)。

每个端点都显示了您在 XML 注释中添加的摘要 (Summary) 和描述 (Description)。

点击一个端点可以展开它，查看更详细的信息，例如请求参数 (Parameters)、请求体模型 (Request body schema) 和响应模型 (Responses)。您甚至可以看到我们通过 [ProducesResponseType] 指定的 HTTP 状态码和对应的模型。

点击 **"Try it out" (尝试一下)** 按钮，您可以直接在 UI 中输入参数并发送请求来测试您的 API。

点击 **"Execute" (执行)** 按钮，您将看到请求的 Curl 命令、请求 URL、响应体 (Response body) 和响应状态码 (Response code)。

# 代码部分
**定义产品模型**

```
// Models/Product.cs
namespace ProductApi.Models
{
    public class Product
    {
        /// <summary>
        /// 产品的唯一标识符。
        /// </summary>
        public int Id { get; set; }

        /// <summary>
        /// 产品的名称。
        /// </summary>
        public string Name { get; set; } = string.Empty;

        /// <summary>
        /// 产品的描述。
        /// </summary>
        public string Description { get; set; } = string.Empty;

        /// <summary>
        /// 产品的价格。
        /// </summary>
        public decimal Price { get; set; }
    }
}
```

**创建产品控制器 (ProductController)**

```
using Microsoft.AspNetCore.Mvc;
using ProductApi.Models;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace ProductApi.Controllers
{
    [Route("api/[controller]")] // 定义路由模板，例如 /api/products
    [ApiController] // 标记这是一个 API 控制器，提供一些默认行为
    public class ProductsController : ControllerBase
    {
        // 模拟一个内存中的数据存储
        private static List<Product> _products = new List<Product>
        {
            new Product { Id = 1, Name = "Laptop", Description = "Powerful laptop for work and gaming", Price = 1200.00m },
            new Product { Id = 2, Name = "Mouse", Description = "Ergonomic wireless mouse", Price = 25.00m },
            new Product { Id = 3, Name = "Keyboard", Description = "Mechanical keyboard with RGB lighting", Price = 75.00m }
        };

        private static int _nextProductId = 4; // 用于生成新的产品ID

        /// <summary>
        /// 获取所有产品。
        /// </summary>
        /// <returns>所有产品的列表。</returns>
        [HttpGet] // HTTP GET 请求，例如 GET /api/products
        [ProducesResponseType(StatusCodes.Status200OK)] // 明确表示成功时返回 200 OK
        public ActionResult<IEnumerable<Product>> GetProducts()
        {
            return Ok(_products); // 返回 200 OK 和产品列表
        }

        /// <summary>
        /// 根据ID获取单个产品。
        /// </summary>
        /// <param name="id">产品的ID。</param>
        /// <returns>指定ID的产品。</returns>
        [HttpGet("{id}")] // HTTP GET 请求，例如 GET /api/products/1
        [ProducesResponseType(StatusCodes.Status200OK)] // 成功时返回 200 OK
        [ProducesResponseType(StatusCodes.Status404NotFound)] // 未找到时返回 404 Not Found
        public ActionResult<Product> GetProduct(int id)
        {
            var product = _products.FirstOrDefault(p => p.Id == id);
            if (product == null)
            {
                return NotFound(); // 返回 404 Not Found
            }
            return Ok(product); // 返回 200 OK 和产品
        }

        /// <summary>
        /// 添加一个新产品。
        /// </summary>
        /// <param name="product">要添加的产品对象。</param>
        /// <returns>创建的产品对象。</returns>
        [HttpPost] // HTTP POST 请求，例如 POST /api/products
        [ProducesResponseType(StatusCodes.Status201Created)] // 成功创建时返回 201 Created
        [ProducesResponseType(StatusCodes.Status400BadRequest)] // 请求无效时返回 400 Bad Request
        public ActionResult<Product> CreateProduct([FromBody] Product product)
        {
            if (product == null || string.IsNullOrWhiteSpace(product.Name))
            {
                return BadRequest("Product name cannot be empty.");
            }

            product.Id = _nextProductId++;
            _products.Add(product);
            // 返回 201 Created，并包含新资源的URI和资源本身
            return CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product);
        }

        /// <summary>
        /// 更新现有产品。
        /// </summary>
        /// <param name="id">要更新产品的ID。</param>
        /// <param name="product">更新后的产品对象。</param>
        /// <returns>无内容响应。</returns>
        [HttpPut("{id}")] // HTTP PUT 请求，例如 PUT /api/products/1
        [ProducesResponseType(StatusCodes.Status204NoContent)] // 成功但无内容返回时 204 No Content
        [ProducesResponseType(StatusCodes.Status400BadRequest)] // 请求无效时 400 Bad Request
        [ProducesResponseType(StatusCodes.Status404NotFound)] // 未找到时 404 Not Found
        public IActionResult UpdateProduct(int id, [FromBody] Product product)
        {
            if (id != product.Id)
            {
                return BadRequest("Product ID mismatch.");
            }

            var existingProduct = _products.FirstOrDefault(p => p.Id == id);
            if (existingProduct == null)
            {
                return NotFound();
            }

            existingProduct.Name = product.Name;
            existingProduct.Description = product.Description;
            existingProduct.Price = product.Price;

            return NoContent(); // 返回 204 No Content
        }

        /// <summary>
        /// 删除一个产品。
        /// </summary>
        /// <param name="id">要删除产品的ID。</param>
        /// <returns>无内容响应。</returns>
        [HttpDelete("{id}")] // HTTP DELETE 请求，例如 DELETE /api/products/1
        [ProducesResponseType(StatusCodes.Status204NoContent)] // 成功但无内容返回时 204 No Content
        [ProducesResponseType(StatusCodes.Status404NotFound)] // 未找到时 404 Not Found
        public IActionResult DeleteProduct(int id)
        {
            var productToRemove = _products.FirstOrDefault(p => p.Id == id);
            if (productToRemove == null)
            {
                return NotFound();
            }

            _products.Remove(productToRemove);
            return NoContent(); // 返回 204 No Content
        }
    }
}
```

**配置 Swagger**

```
// Program.cs
using Microsoft.OpenApi.Models; // 需要引用这个命名空间
using System.Reflection; // 用于获取XML注释文件路径

var builder = WebApplication.CreateBuilder(args);

// 添加服务到容器。
builder.Services.AddControllers(); // 添加控制器支持

// 配置 Swagger/OpenAPI 服务
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Version = "v1",
        Title = "产品管理 API",
        Description = "一个用于管理产品的简单 ASP.NET Core Web API",
        TermsOfService = new Uri("https://example.com/terms"),
        Contact = new OpenApiContact
        {
            Name = "示例联系人",
            Url = new Uri("https://example.com/contact")
        },
        License = new OpenApiLicense
        {
            Name = "示例许可证",
            Url = new Uri("https://example.com/license")
        }
    });

    // 启用 XML 注释以生成更详细的 Swagger 文档
    // 首先，确保在项目文件 (.csproj) 中启用了 XML 文档生成：
    // <PropertyGroup>
    //   <GenerateDocumentationFile>true</GenerateDocumentationFile>
    //   <NoWarn>$(NoWarn);1591</NoWarn>
    // </PropertyGroup>
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    options.IncludeXmlComments(xmlPath);
});

var app = builder.Build();

// 配置 HTTP 请求管道。
if (app.Environment.IsDevelopment())
{
    // 在开发环境中启用 Swagger UI
    app.UseSwagger();
    app.UseSwaggerUI(options =>
    {
        options.SwaggerEndpoint("/swagger/v1/swagger.json", "产品管理 API v1");
        options.RoutePrefix = "swagger"; // 让 Swagger UI 成为应用程序的根页面 (例如: http://localhost:xxxx/)
        options.DocumentTitle = "产品 API 文档";
    });
}

app.UseHttpsRedirection(); // 强制使用 HTTPS

app.UseAuthorization(); // 使用授权中间件 (如果您的 API 需要授权)

app.MapControllers(); // 将控制器映射到路由

app.Run();
```
** options.RoutePrefix = "swagger" **
<img width="1448" height="876" alt="Screenshot 2025-07-31 165333" src="https://github.com/user-attachments/assets/7448bad6-81c6-4402-bb74-0f262ac72a3d" />
