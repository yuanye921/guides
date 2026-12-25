---
title: "预言家API站指南"
description: "按步骤完成购买、充值、密钥填写、模型渠道选择与常见报错排查。"
date: "2026-05-28"
order: 1
slug: "yuyanjia-api"
source: "https://guides.yuyanjia.top/guides/yuyanjia-api"
---

:::success

## 🛍️ 购买方式说明

点击下方方案，即可直达对应教程板块。

<div class="choice-grid">
  <a class="choice-card" href="#方案一直购密钥">
    <span>方案一</span>
    <strong>直购密钥</strong>
    <em>懒人首选</em>
    <small>买完直接复制 sk- 密钥，粘贴进 APP 设置即可使用。</small>
    <b>适合：没有 QQ 邮箱，无法验证注册账号的同学。</b>
  </a>
  <a class="choice-card" href="#方案二注册账号充值额度">
    <span>方案二</span>
    <strong>注册账号，充值额度</strong>
    <em>掌控全场</em>
    <small>先注册 API 站账号（仅支持 QQ 邮箱验证），可支付宝直充或兑换码充值。</small>
    <b>有签到及邀请福利，适合：想看清楚钱花在哪的同学。</b>
  </a>
  <a class="choice-card choice-card-guide" href="#api-basics">
    <span>第一次使用 API？</span>
    <strong>先看懂“地址、钥匙、员工”</strong>
    <em>新手补课</em>
    <small>三分钟弄懂 Base URL、API Key 和模型，顺便避开最常见的配置错误。</small>
    <b>跳到通俗易懂版 ↓</b>
  </a>
</div>

:::

## 方案一：直购密钥

购买地址：[https://shop.yuyanjia.top/](https://shop.yuyanjia.top/)

分类切换至【API密钥】，选择自己想要的额度

:::danger
**注意检查一下商品是【密钥】，别买成兑换码了**

:::

![](/assets/yuyanjia-api/step-01.png)

:::danger

### ⚠️ 付款后重要提示 (必读)

**1. ⏳ 请耐心等待跳转**

**付款成功后，千万别急着关闭页面！**

由于网络延迟，系统有时需要几秒钟来确认收款并自动跳转到卡密页。给它一点时间，卡密马上就出来。

**2. 🔍 页面关了怎么办？**

如果你不小心手滑提前关掉了页面，或者跳转失败了，别慌！

**回到购买页面**，点击顶部的 **【订单查询】 -> 选择 【下单邮箱查询】**，输入你的邮箱就能找回卡密。

**3. 🛠️ 遇到异常找博主**

如果钱扣了，查询也没结果（可能是我在睡觉，监听掉了），请**直接带上【付款截图】和【下单邮箱】来戳我**。

放心，只要钱付了，我一定给你补单，绝对不会让你白花钱！

:::

:::color1

### ✅ 提取密钥指南

付款成功后，你会看到一串**以 sk- 开头的一长串字母，这就是你的魔法杖芯（API 密钥）**。

**操作步骤：**

**全选复制：** 请务必从头到尾完整复制，**包括前面的 sk- 两个字母**！ 少一个字符都无法使用。

**妥善保存：** 建议立刻粘贴到你的备忘录或微信文件传输助手里备份。（省得以后找起来麻烦）。

:::

回到我们的 APP，点击设置齿轮。

:::color4
**将 【快速预设】 切换为 【预言家API】。**

:::

:::danger
API 密钥栏：粘贴刚才复制的密钥。

:::

点击【保存设置】

:::color1
再次打开设置时，快速预设栏会跳回自定义，不用理会它。

请核对这三类信息：

<ul class="guide-url-list">
  <li class="guide-url-item">
    <span class="guide-url-label"><strong>URL（主站，香港）：</strong></span>
    <a class="guide-url-value" href="https://api.yuyanjia.top/v1">https://api.yuyanjia.top/v1</a>
  </li>
  <li class="guide-url-item">
    <span class="guide-url-label"><strong>URL（备用，北京）：</strong></span>
    <a class="guide-url-value" href="https://82.156.90.32:3010/v1">https://82.156.90.32:3010/v1</a>
  </li>
  <li><strong>密钥：</strong>已粘贴刚才复制的密钥</li>
  <li><strong>模型：</strong>保持默认或按下方建议选择</li>
</ul>

这两个 URL 都是同一个 API 站的入口，选择自己能用的就好。一般先用主站；主站打不开再试备用。

只要 URL、密钥、模型对上，就可以保存使用。

:::

![](/assets/yuyanjia-api/step-02.png)

OK，大功告成，现在就可以去聊天了！

### 🔎 密钥余额查询

如果想确认直购密钥的额度是否到账，或之后想看剩余额度，可以打开 [密钥余额查询](https://balance-checker.yuyanjia.top)，粘贴刚才复制的 sk- 密钥查看。

## 方案二：注册账号，充值额度

### 一、注册

点击链接注册：

<ul class="guide-url-list">
  <li class="guide-url-item">
    <span class="guide-url-label"><strong>主站：</strong></span>
    <a class="guide-url-value" href="https://api.yuyanjia.top/sign-up">https://api.yuyanjia.top/sign-up</a>
  </li>
  <li class="guide-url-item">
    <span class="guide-url-label"><strong>备用入口：</strong></span>
    <a class="guide-url-value" href="https://82.156.90.32:3010/sign-up">https://82.156.90.32:3010/sign-up</a>
  </li>
</ul>

:::color1
注册账号目前**仅支持 QQ 邮箱验证**。注册后可以使用每日签到和邀请福利，额度、充值记录、消耗明细也都可以在账号里查看。

这两个注册链接也是同一个站子的入口，选择自己能打开的那个就好。

**多次发送还是收不到验证码？按这个顺序排查：**

1. 先去 QQ 邮箱的**垃圾箱**里找一下。
2. 垃圾箱也没有，再检查邮件是不是被系统拦截了。
3. 不知道在哪里检查，可以照着这篇教程操作：👉 [QQ 邮箱收不到验证码排查教程（小红书）](https://xhslink.cn/o/AA84yRjngXY)

如果全部排查过还是收不到，或者没有 QQ 邮箱，建议回到上面的【方案一：直购密钥】。

:::

![](/assets/yuyanjia-api/step-03.png)

### 二、充值

注册完成后，点击菜单的 【控制台】 →左侧菜单栏 【钱包管理】。

![](/assets/yuyanjia-api/step-04.png)

#### 方式一：支付宝直充

如果你想省去购买兑换码的步骤，可以直接在钱包管理里选择充值金额，付款方式选择【支付宝当面付】。

支付宝直充会收取 **0.6% 手续费**，例如充值 10 元，需要支付 10.06 元。支付成功后额度会直接进入账号余额，不需要兑换码，也不会生成兑换码订单。

#### 方式二：购买兑换码

点击【购买兑换码】

![](/assets/yuyanjia-api/step-05.png)

分类切换至【API站充值】

![](/assets/yuyanjia-api/step-06.png)

获得卡密后，回到api站，兑换额度即可

![](/assets/yuyanjia-api/step-07.png)

### 三、锻造密钥(API KEY)

点击菜单的 【控制台】 →左侧菜单栏 【令牌管理】 → 【添加令牌】。

![](/assets/yuyanjia-api/step-08.png)

:::danger
请按下面这样填：

- **名称：** 随便填（比如“霍格沃茨”）。
- **过期时间：** 一定要选“永不过期”。
- **额度：** 开启【无限额度】。
- **访问限制：** 留空默认即可。

最后点击【提交】。

:::

![](/assets/yuyanjia-api/step-09.png)

点击红框图标，可以直接复制你的密钥

![](/assets/yuyanjia-api/step-10.png)

### 四、APP 注入能量

回到我们的 APP，点击设置齿轮。

:::color4
**将 【快速预设】 切换为 【预言家API】。**

:::

:::danger
API 密钥栏：粘贴刚才复制的密钥。

:::

![](/assets/yuyanjia-api/step-11.png)

点击【保存设置】

:::color1
再次打开设置时，快速预设栏会跳回自定义，不用理会它。

请核对这三类信息：

<ul class="guide-url-list">
  <li class="guide-url-item">
    <span class="guide-url-label"><strong>URL（主站，香港）：</strong></span>
    <a class="guide-url-value" href="https://api.yuyanjia.top/v1">https://api.yuyanjia.top/v1</a>
  </li>
  <li class="guide-url-item">
    <span class="guide-url-label"><strong>URL（备用，北京）：</strong></span>
    <a class="guide-url-value" href="https://82.156.90.32:3010/v1">https://82.156.90.32:3010/v1</a>
  </li>
  <li><strong>密钥：</strong>已粘贴刚才复制的密钥</li>
  <li><strong>模型：</strong>保持默认或按下方建议选择</li>
</ul>

这两个 URL 都是同一个 API 站的入口，选择自己能用的就好。一般先用主站；主站打不开再试备用。

只要 URL、密钥、模型对上，就可以保存使用。

:::

<section class="api-basics" id="api-basics" aria-labelledby="api-basics-title">
  <header class="api-basics-header">
    <div>
      <span class="api-basics-kicker">新手补课 · 老手可跳过</span>
      <h2 id="api-basics-title">🪄 什么是 API？</h2>
      <p>预言家 TV 的文游需要 AI 大模型帮你续写剧情。你可以把提供 AI 服务的平台想成一家“魔法公司”，而 APP 就像替你送信的猫头鹰。</p>
    </div>
    <a class="api-basics-back" href="#购买方式说明">↑ 返回购买方式</a>
  </header>
  <div class="api-parts" aria-label="API 的三个组成部分">
    <article class="api-part">
      <span class="api-part-icon" aria-hidden="true">🏢</span>
      <div>
        <small>Base URL · 地址</small>
        <h3>公司的办公地址</h3>
        <p>告诉猫头鹰应该去哪里送信。</p>
      </div>
    </article>
    <article class="api-part">
      <span class="api-part-icon" aria-hidden="true">🔑</span>
      <div>
        <small>API Key · 密钥</small>
        <h3>公司的通行证</h3>
        <p>证明平台允许你使用它的服务。</p>
      </div>
    </article>
    <article class="api-part">
      <span class="api-part-icon" aria-hidden="true">🤖</span>
      <div>
        <small>Model · 模型</small>
        <h3>负责回信的员工</h3>
        <p>比如 Gemini、Claude、DeepSeek。</p>
      </div>
    </article>
  </div>
  <div class="api-match-rule">
    <span>魔法生效公式</span>
    <strong>地址 ＋ 钥匙 ＋ 员工 ＝ 顺利回信</strong>
    <p>三样东西必须来自互相匹配的平台，少一样或填错一样都不行。</p>
  </div>
  <div class="api-error-list">
    <article class="api-error-item">
      <span class="api-error-index">01</span>
      <div>
        <h3>钥匙不是自己编的密码</h3>
        <p>API Key 必须由你准备使用的平台生成。可以去对应平台注册账号后创建，也可以从它提供的正规渠道购买现成密钥；从哪家拿到密钥，就使用哪家给出的地址和模型。</p>
        <p class="api-error-note">密钥和银行卡密码差不多重要：复制时一个字符都不能少，也不要发给陌生人或放进公开截图。</p>
      </div>
    </article>
    <article class="api-error-item">
      <span class="api-error-index">02</span>
      <div>
        <h3>别把钥匙插错门</h3>
        <p>拿到 A 平台的密钥，就要填写 A 平台的 Base URL。拿着 B 公司的钥匙去开 A 公司的门，密钥本身没错也不会有反应。</p>
      </div>
    </article>
    <article class="api-error-item">
      <span class="api-error-index">03</span>
      <div>
        <h3>别叫错员工的“工号”</h3>
        <p>中转站为了区分渠道，模型名称通常会带上 <code>[enterprise]</code>、<code>[MAXCC]</code> 之类的前缀。手动复制时必须连同括号一起复制完整，少一个符号都可能找不到模型。</p>
      </div>
    </article>
  </div>
  <aside class="api-pull-guide">
    <div class="api-pull-copy">
      <span>最省事的正确姿势</span>
      <h3>能拉取模型，就别自己手打工号</h3>
      <p>现在大多数 APP 都会直接读取这家平台有哪些员工，让它替你抄名字最稳妥。</p>
    </div>
    <ol>
      <li><span>1</span>填好 Base URL 和 API Key</li>
      <li><span>2</span>点击【拉取模型】或【刷新模型列表】</li>
      <li><span>3</span>直接从列表里选择，不要自己手打</li>
    </ol>
  </aside>
  <footer class="api-checklist">
    <span>还是用不了？</span>
    <p>按顺序检查：<strong>地址是否完整 → 密钥是否完整 → 模型是否来自正确的平台。</strong> 多数 API 问题都藏在这三处。</p>
    <a href="#购买方式说明">看懂了，返回购买方式 ↑</a>
  </footer>
</section>

## 🧠 模型选择建议

为了保证大家的体验，站内所有模型我都亲自测试筛选过。

没有完美的模型，只有最适合当下的。 如果遇到报错，请灵活切换备用渠道！

### 💰 按量计费和按次计费，怎么选？

<div class="billing-guide" aria-label="按量计费和按次计费说明">
  <p class="billing-lead">简单说：一个是按“用了多少”算钱，一个是按“发了几次”算钱。</p>
  <div class="billing-grid">
    <article class="billing-card billing-card-meter">
      <div class="billing-card-title">
        <span class="billing-card-icon" aria-hidden="true">📏</span>
        <div>
          <h4>按量计费</h4>
          <span>像看水表，用多少算多少</span>
        </div>
      </div>
      <p>这里的“输入”不只是你这一轮刚发出去的那句话。</p>
      <div class="billing-callout">
        <strong>模型能读到的，也可能算进输入</strong>
        <p>比如内部提示词、人物卡、预设、世界书，以及可读取的聊天历史。上下文越长，一轮实际用掉的量就可能越多。</p>
      </div>
      <p class="billing-card-footnote">模型最后写出来的回复也会计入消耗。适合平时短聊、想用多少付多少的人；跑长剧情时要留意余额。</p>
    </article>
    <article class="billing-card billing-card-request">
      <div class="billing-card-title">
        <span class="billing-card-icon" aria-hidden="true">🎫</span>
        <div>
          <h4>按次计费</h4>
          <span>像坐车，一次请求算一张票</span>
        </div>
      </div>
      <p>发起一次请求就收一次固定费用，通常不用一直盯着回复有多少字。</p>
      <div class="billing-callout">
        <strong>长回复、长剧情更省心</strong>
        <p>不过重新发送一次，通常就会再算一次；不同渠道的稳定性、排队情况和单次价格也可能差很多。</p>
      </div>
      <p class="billing-card-footnote">适合经常写长文、想少操心字数的人。</p>
    </article>
  </div>
  <section class="billing-choice">
    <div class="billing-choice-heading">
      <span aria-hidden="true">🧭</span>
      <div>
        <h4>可以这样选</h4>
        <p>按自己的聊天习惯挑，不用死记规则。</p>
      </div>
    </div>
    <div class="billing-choice-list">
      <div class="billing-choice-item">
        <strong>想省心跑长文</strong>
        <span>经常让模型写很多 → 优先看按次计费</span>
      </div>
      <div class="billing-choice-item">
        <strong>平时主要是短聊</strong>
        <span>想按实际用量付费 → 可以选按量计费</span>
      </div>
    </div>
    <p class="billing-note">具体价格和规则，还是以模型广场当前显示的说明为准。</p>
  </section>
</div>

### ⚖️ 选渠小科普：API 的价格其实没什么门道，一分价钱一分货

经常有同学好奇，为什么看似同款的模型和渠道，价格能差出好几倍？其实背后主要就差在这三件事上：

<div class="pool-primer" aria-label="行业选渠与号池成本科普">
  <div class="pool-primer-grid">
    <article class="pool-primer-card pool-primer-card-blue">
      <div class="pool-primer-top">
        <span class="pool-primer-icon" aria-hidden="true">🛡️</span>
        <span class="pool-primer-index">01</span>
      </div>
      <h4>同一种渠道，号池档位与纯净度不同</h4>
      <p>哪怕渠道名字一样，背后的账号成本也差很多：免费试用池与正价付费池、个人订阅与企业订阅（比如 Kiro 的个人版与企业版）、不同会员档位（比如 GPT 的 Plus、Pro 与 UltraFast 等高配池），拿货价本就不在一个层级。此外还有账号纯净度的区别——一些廉价黑号池甚至会被官方暗中降权、静默路由到低级模型，看着名字没变，实际体感却天差地别。</p>
    </article>
    <article class="pool-primer-card pool-primer-card-violet">
      <div class="pool-primer-top">
        <span class="pool-primer-icon" aria-hidden="true">🎛️</span>
        <span class="pool-primer-index">02</span>
      </div>
      <h4>同一个模型，部署的算力与精度不同</h4>
      <p>顶着一模一样的模型名，底层跑的可能是满血原版，也可能是为了省显卡成本而压缩过的降精度版——这在支持代理商自部署的国产模型上比较常见。压缩版单价便宜，日常短聊或许不明显，但一跑复杂设定或长篇剧情，逻辑连贯度与文笔细腻度就容易打折扣。</p>
    </article>
    <article class="pool-primer-card pool-primer-card-gold">
      <div class="pool-primer-top">
        <span class="pool-primer-icon" aria-hidden="true">🏷️</span>
        <span class="pool-primer-index">03</span>
      </div>
      <h4>名字看着像，底层未必是一回事</h4>
      <p>就像 <strong>Giorgio Armani</strong> 和 <strong>Emporio Armani</strong> 确实都是阿玛尼，也不能说卖假货，但定位和价格却天差地别。API 圈也常见类似的文字游戏——比如把免绑卡的快速体验接口简写标成官方云正向，或把同生态的廉价工具逆向统称标为高价主线渠道。名字看着都沾边，底层成本和质量其实根本不是一回事。</p>
    </article>
  </div>
  <p class="pool-primer-note">总的来说，API 的价格其实没什么神秘门道，就是朴素的<strong>“一分价钱一分货”</strong>。本站从高配直连到平价尝鲜号池均有接入，丰俭由人，只坚持如实标注源头，让大家每一分钱都花得明明白白。</p>
</div>

<div class="channel-lead-bar">
  <p>以下渠道说明与 API 主站 <strong>模型说明</strong> 保持同步，实时上下架与具体费率以模型广场显示为准。</p>
  <div class="channel-lead-links">
    <a href="https://api.yuyanjia.top/docs" target="_blank" rel="noreferrer">📖 打开主站实时模型说明 ↗</a>
    <a href="https://api.yuyanjia.top/pricing" target="_blank" rel="noreferrer">🔮 前往模型广场查实时价格 ↗</a>
  </div>
</div>

### 💎 Gemini 系列（日常主力推荐）

理解均衡、上下文超长，从按次新手主推、多模态读图性价比款、Ultra 高阶双选到官方正向与低价备胎分层清晰。

<div class="channel-grid">
  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[enterprise]</span>
        <span class="channel-badge">新手主推</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按次计费</span>
        <span class="channel-stars" aria-label="推荐度5星">★★★★★</span>
      </div>
    </div>
    <h4>Google Gemini Enterprise · 新手主推</h4>
    <div class="channel-models">gemini-2.5-pro / 3.1-pro / 3.8-flash / gemini-4 系列（含 -search 联网版）</div>
    <p>Gemini 目前的新手主力渠道，相对稳定、型号覆盖全（含 <code>-search</code> 联网版），智商与单次价格均衡。RP 剧情逻辑稳、人设记忆扎实；走商业企业体系所以<strong>甲比 AI Studio（AIS）温和一些，但 4 系整体仍有官方常规安全甲</strong>。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>不支持多模态（读图）；纯跑 RP 剧情建议选不带 <code>-search</code> 的型号，避免实时联网搜索导致出戏。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[pla]</span>
        <span class="channel-badge">支持多模态</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按次计费</span>
        <span class="channel-stars" aria-label="推荐度5星">★★★★★</span>
      </div>
    </div>
    <h4>Google Playground · 性价比与读图主推</h4>
    <div class="channel-models">gemini-3.8-flash / gemini-4-argon, carbon, hydrogen, neon（含 -search 联网版）</div>
    <p>谷歌官方 Playground 按次渠道，属于性价比主推，支持多模态（读图）及可选 <code>-search</code> 联网。RP 行文自然灵动、接梗积极，<strong>甲属谷歌官方常规中等水准</strong>（偶遇敏感词拦截需微调输入措辞，原地重刷无效）。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>同在 <code>[pla]</code> 下不同型号单次定价有高低档位之分（<code>3.8-flash</code> 与 <code>4-hydrogen</code> 最实惠，<code>4-argon</code>、<code>4-neon</code>、<code>4-carbon</code> 相对更高）；选用前建议在模型广场看一眼实时单价。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[ultra] / [ultra次]</span>
        <span class="channel-badge">按量 &amp; 按次双选</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量 / 按次</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>Google Ultra 高阶订阅 · 按量与按次双选</h4>
    <div class="channel-models">[ultra]gemini-4-carbon, neon, hydrogen / [ultra次]gemini-4-carbon, neon</div>
    <p>源自谷歌高阶 Ultra 订阅体系，提供两种计费：<code>[ultra]</code> 为按量计费（短聊精算划算），<code>[ultra次]</code> 为按次一口价且支持读图（跑酒馆厚世界书长回复省心不盯字数）。4 系旗舰智商在线、推剧情干脆利落；<strong>甲属谷歌官方中等偏严水准</strong>——比反重力的动态外审温和，也比 AIS 少一些无脑词库误杀，高张力剧情建议搭配成熟酒馆预设。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong><code>[ultra次]gemini-4-carbon</code> 底层偏向低延迟快响应直出，<code>4-neon</code> 带适度思考链；订阅池高峰偶有排队，遇限流可切 <code>[pla]</code> 或 <code>[enterprise]</code> 接力。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[anti量] / [anti特价]</span>
        <span class="channel-badge">高缓正价 / 无缓特价</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量计费</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>Antigravity 高质量按量 · 高缓正价与无缓特价</h4>
    <div class="channel-models">gemini-4-carbon / gemini-4-neon / gemini-4-hydrogen</div>
    <p>Antigravity 高质量按量路线，满血推理脑子极好、RP 逻辑与文笔质感出众；但<strong>甲在 Gemini 全系里最厚（带有动态外部审查机制）</strong>，高冲突或擦边内容较易触发截断/空回，更适合清水剧情向或搭配针对性防截断预设。现分两档：<code>[anti量]</code> 基础单价偏高但带高命中缓存折扣；<code>[anti特价]</code> 基础单价更低但上游无缓存（全程按输入计费）。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>大致以 <strong>20K~25K 上下文</strong>为选型参考分界——短上下文闲聊/新开档通常 <code>[anti特价]</code> 更省，中长上下文连续对话往往 <code>[anti量]</code> 靠缓存更划算（受前端拼接、思考长度与聊天间隔影响，<strong>最终花费以实际调用记录为准</strong>）。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[官V]</span>
        <span class="channel-badge">VT 温和甲</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量计费</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>Vertex AI 官方正向</h4>
    <div class="channel-models">gemini-3.1-pro-preview / 3.7~3.8-flash / helium / gemini-4-argon, carbon, hydrogen, neon</div>
    <p>Google Cloud Vertex AI 商业云官方正向，原汁原味无降智，RP 细节铺陈与长文稳定性上限极高；<strong>商业云 VT 路线的甲在 Gemini 官方源里最温和</strong>（极少出现 AIS 的日常敏感词误判），非常适合在 AIS 撞 400 时切过来过剧情。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>按量价格偏贵且高峰偶有限流波动；若遇抽风可随时切回 <code>[enterprise]</code> 或 <code>[pla]</code>。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[官A]</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量计费</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>AI Studio 官方正向</h4>
    <div class="channel-models">gemini-3.1-pro-preview / 3.7~3.8-flash / helium / gemini-4-carbon, neon, hydrogen / gemma-4-31b-it</div>
    <p>Google AI Studio 官方正向渠道，和 Vertex（<code>[官V]</code>）同属第一梯队满血原版源，RP 智商与输出质感极佳；但<strong>自带 AIS 严苛前置词库甲，较易把普通字眼误判为 400 敏感词</strong>（撞上时原地重 roll 无效，需删改排查触发词或切 <code>[官V]</code>）。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>官方配额吃紧、稳定性一般、容易断货，且价格随市场行情波动较大。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[ais逆]</span>
        <span class="channel-badge">按量高性价比</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量计费</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>AI Studio 逆向实惠按量</h4>
    <div class="channel-models">gemini-3.1-pro-preview / 3.8-flash / gemini-4-argon, carbon, hydrogen, neon</div>
    <p>AI Studio 逆向按量渠道（兼容 Gemini 与 OpenAI 接口），相比正向单价亲民很多，日常 RP 性价比突出；<strong>因底层同属 AIS 路线，同样带有 AIS 前置敏感词甲</strong>。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>逆向号池高峰期稳定性偶有波动，遇到报错时可随时切去 <code>[enterprise]</code> 或 <code>[pla]</code> 兜底。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[官逆]</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按次计费</span>
        <span class="channel-stars" aria-label="推荐度3星">★★★☆☆</span>
      </div>
    </div>
    <h4>官方网页端逆向</h4>
    <div class="channel-models">gemini-3.1-pro / gemini-3.6~3.8-flash / gemini-4-argon</div>
    <p>Gemini 官方网页端逆向按次渠道，单次价格便宜，适合低成本清水日常随聊；<strong>受网页端环境封装与较厚的网页安全甲限制，RP 深度与破甲自由度一般</strong>。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>跑复杂厚世界书或高张力剧情建议换高阶渠道。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[ver次]</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按次计费</span>
        <span class="channel-stars" aria-label="推荐度3星">★★★☆☆</span>
      </div>
    </div>
    <h4>Vertex 快速模式 · 超低价备胎</h4>
    <div class="channel-models">gemini-3.1-pro-preview / gemini-3.5~3.8-flash / gemini-4-neon</div>
    <p>走谷歌 Vertex 快速模式（Express）原生接口的按次白菜价渠道，调通时不降智且享 VT 较温和的审查尺度，适合低成本尝鲜。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>这个渠道非常不稳定，能不能用全看运气！能用的时候很香，报错时直接切回主力线路即可，千万别当唯一主力。</p>
  </article>
</div>

### 🎭 Claude 系列（细腻文笔与情绪张力）

文字质感细腻、人物潜台词与情绪拉扯拿手，涵盖日常主力 MAXCC、A 社纯血官转、贵妇文笔 AWS / 企业直连与各档平价路线。

<div class="channel-grid">
  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[MAXCC] / [MAXCC特价]</span>
        <span class="channel-badge">综合主力首选</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量计费</span>
        <span class="channel-stars" aria-label="推荐度5星">★★★★★</span>
      </div>
    </div>
    <h4>CC 路线主力旗舰 &amp; 特价实惠双档</h4>
    <div class="channel-models">claude-fable-5~5-2 / opus-4-6~5-6 / sonnet-4-6~5-6（[MAXCC] 含 4-6-thinking）</div>
    <p>目前站内 Claude <strong>酒馆 RP 与日常长跑的绝对主力</strong>，分两档按需选择：<code>[MAXCC]</code> 为大号池综合旗舰，智商、人设贴合度、细腻拉扯感与号池容量最均衡，<strong>甲薄厚适中偏友好（主流酒馆预设基本都能丝滑破甲，极少无故说教）</strong>；<code>[MAXCC特价]</code> 同走 CC 路线但按量费率明显更低，适合精打细算尝鲜。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong><code>[MAXCC特价]</code> 号池更小、高峰稳定性稍逊，且<strong>部分特价号源自带防封系统提示词（相当于多穿了一层薄内甲）</strong>，极少数敏感剧情可能略微拘谨或影响文风，追求纯净发挥优先选 <code>[MAXCC]</code>。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[A社官转]</span>
        <span class="channel-badge">纯血官转</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量计费</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>Anthropic 本家官方直转 · 纯血天花板备胎</h4>
    <div class="channel-models">claude-fable-5, 5-2 / claude-opus-5, 5-5, 5-6 / claude-sonnet-5-6</div>
    <p>直通 <strong>Anthropic 本家官方第一方 API</strong>（兼容 Anthropic / OpenAI 双接口、支持原生 1M 上下文与缓存折扣），零附加系统提示词、零掺水。<strong>RP 表现力属教科书级原版天花板，人物微表情、潜台词张力与长线伏笔极稳；甲为 A 社原厂标准甲</strong>——没有第三方防封脏词加甲，配合常规酒馆预设好推不僵硬（仅对极端红线词有原厂拦截）。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>本家官转成本极高（站内克系最贵档），且受 A 社风控配额限制随时可能拉闸断供；推荐与 <code>[or]</code> 一样作为追求极致纯净文笔的高阶备胎/品鉴线，日常主力长跑请以 <code>[MAXCC]</code> 为主。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[企业直连] / [aws]</span>
        <span class="channel-badge">T0 文笔 · 空回补偿</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量计费</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>AWS Bedrock 企业直连 &amp; 官云正向 · 贵妇级 T0 文笔</h4>
    <div class="channel-models">claude-fable-5~5-2 / claude-opus-4-6~5-6 / claude-sonnet-4-6~5-6</div>
    <p>两条均走亚马逊 <strong>AWS Bedrock 官方商业云正向路线</strong>（<code>[企业直连]</code> 走高配企业云通道、支持原生 1M 上下文；<code>[aws]</code> 核心 Opus / Fable 型号已开启控制台自助空回补偿），兼容双接口与缓存折扣，零附加系统提示词。<strong>RP 圈公认的“贵妇级 T0 文笔”，辞藻华丽细腻、氛围渲染拉满；且商业云策略下甲相当温和丝滑</strong>，搭配酒馆预填充预设破甲极顺、罕有出戏说教。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>价格同属高阶昂贵梯队，且 AWS 上游货源长期偏紧、容易断货波动，<strong>不作为唯一日常口粮推荐</strong>——有货且预算充裕时跑关键重头戏极香，平时请备好 <code>[MAXCC]</code>。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[aws逆]</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按次计费</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>实惠按次 AWS 逆向</h4>
    <div class="channel-models">claude-opus-4-6 / 4-7 / 4-8 / 5</div>
    <p>AWS 路线的逆向按次一口价渠道，保留了 AWS 端 Opus 细腻自然的 RP 文笔底子与<strong>相对温和好推的甲</strong>，跑酒馆厚世界书、刷长篇回复不用盯着字数心疼钱。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>逆向号池在高峰期偶有响应波动或轻度截断，遇报错重刷一次或切 <code>[MAXCC]</code> 即可。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[cursor]</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量计费</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>平价聪明款</h4>
    <div class="channel-models">claude-opus-5, 5-5 / claude-sonnet-5, 5-5</div>
    <p>平价克劳德档位里脑子最灵光的一档，人设维持与剧情逻辑明显强于入门 <code>[kiro]</code>；<strong>甲不算厚、常规破甲能过，只是底层略带一丝编程工具端的冷静理性底色</strong>，酒馆里用成熟文风预设压一下表现很不错。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>稳定性比高阶渠道稍差，且上下文上限约 20 万，超长聊天记得及时总结或开新档。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[薄甲逆] / [薄逆量]</span>
        <span class="channel-badge">宽松薄甲</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按次 / 按量</span>
        <span class="channel-stars" aria-label="推荐度3星">★★★☆☆</span>
      </div>
    </div>
    <h4>薄甲逆向 · 按次与按量两版</h4>
    <div class="channel-models">claude-opus-4-5~5-5 / claude-sonnet-4-5~5-5（含 -thinking）</div>
    <p>主打<strong>审查限制宽松、甲薄好推</strong>（对激烈冲突或高张力剧情容忍度高），同一号源分 <code>[薄甲逆]</code>（按次计费，写长文省心）与 <code>[薄逆量]</code>（按量计费，短聊划算）两版。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>近期整体智商与文笔灵气不如从前，偶有模板化降智感，仅建议特定薄甲需求备选；主力剧情优先选 <code>[MAXCC]</code> 或 <code>[MAXCC特价]</code>。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[kiro] / [企业kiro]</span>
        <span class="channel-badge">地板价 &amp; 企业稳池</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量计费</span>
        <span class="channel-stars" aria-label="推荐度3星">★★★☆☆</span>
      </div>
    </div>
    <h4>平价入门款 &amp; 企业高稳升级版</h4>
    <div class="channel-models">claude-fable-5, 5-1 / opus-4-6~5-5 / sonnet-4-6~5-5</div>
    <p>Kiro 路线现提供两档号源：<code>[kiro]</code> 为个人号池，属全站 Claude 按量地板价，适合低预算日常随聊；<code>[企业kiro]</code> 采用正规企业订阅席位，费率略高一点，但<strong>号池纯净度、高峰不断流稳定性与长输出表现明显优于个人日抛池</strong>。底层同调 AWS 上的 Claude，<strong>甲不算厚、日常轻度破甲不难</strong>，但因工具链封装，文学细腻度偏朴实。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>复杂伏笔与多角色长线剧情追踪弱于 <code>[cursor]</code> 及 <code>[MAXCC]</code>，更适合日常甜饼、小手机轻互动或省钱刷楼；跑重度长篇建议往上加一档。</p>
  </article>
</div>

### 🧩 OpenAI / GPT 系列（剧情策划与生产力）

逻辑清晰、擅长消化百万级超长世界书设定、梳理大纲总结与办公编程，提供三档价位选择。

<div class="channel-grid">
  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[AZ]</span>
        <span class="channel-badge">企业级高稳</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量 / 阶梯</span>
        <span class="channel-stars" aria-label="推荐度5星">★★★★★</span>
      </div>
    </div>
    <h4>微软 Azure 企业正向</h4>
    <div class="channel-models">[AZ]gpt-5.6-sol, terra / [AZ]gpt-6 ~ 6.2 astra, sol, terra</div>
    <p>微软 Azure OpenAI 官方正向渠道，质量高、延迟干净、稳定性拔尖。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>价格比较贵（GPT 系列最高），适合看重高稳定性的严肃任务或高预算玩家。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">gpt-*</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">动态阶梯计费</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>无前缀标准主线 GPT</h4>
    <div class="channel-models">gpt-5.6-sol, terra / gpt-6 ~ 6.2 astra, sol</div>
    <p>无前缀标准主线 GPT（双档上下文阶梯计费），擅长读超长世界书、理清人物关系、总结长聊天记录或日常处理工作。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>不是专门为恋爱 RP 调教的，人物语气有时像认真过头的编剧；追求细腻文笔建议看 Claude。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[特价]</span>
        <span class="channel-badge">极致性价比</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">动态阶梯计费</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>Codex 日抛号池超值款</h4>
    <div class="channel-models">[特价]gpt-5.6-sol / [特价]gpt-6 ~ 6.2 astra, sol, terra</div>
    <p>走 Codex 日抛号池渠道，非常便宜（仅为常规渠道零头），而且日常稳定性还行，性价比拉满。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>因属于日抛轮换号池，偶发报错时重试一次或切回无前缀 <code>gpt-*</code> 即可。</p>
  </article>
</div>

### 🌐 OpenRouter 官方聚合（高稳应急备胎与 Gemma 强推）

官方正价充值直通上游，兼顾 AWS / Vertex 挂掉时的高质量备胎应急与高网感日常闲聊精选。

<div class="channel-grid">
  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[or]</span>
        <span class="channel-badge">稳定性强 · 墙裂推 Gemma</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量计费</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>OpenRouter 官方正价充值 · 救急备胎与 Gemma 强推</h4>
    <div class="channel-models">[or]gemma-4-31b / [or]glm-5.2 / [or]claude-opus-4-6 / [or]gemini-4-argon</div>
    <p>官方正价充值渠道，稳定性强！非常适合追求高质量的宝宝在 AWS 和 Vertex 挂掉的时候当备胎应急。目前只接了几个 RP 热门模型，墙裂推荐 <code>[or]gemma-4-31b</code>——网感很强，非常适合日常闲聊！</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>官方正价充值所以价格很贵（而且利润非常低 TAT），建议优先在主力渠道挂掉时当备胎应急；目前只接了几个热门款，有其他需求的模型可以给我说，我再来接！</p>
  </article>
</div>

### 🌙 国产旗舰、Grok 与自建号池

站内所有无前缀国模均为官方直连渠道：跑 RP 相对来说 GLM 更好一些，Grok 放得开，其他国模更适合工作与生产力。

<div class="channel-grid">
  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">glm-* / [or]glm</span>
        <span class="channel-badge">国模 RP 头牌 · 5.2 归来</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量计费</span>
        <span class="channel-stars" aria-label="推荐度5星">★★★★★</span>
      </div>
    </div>
    <h4>智谱 GLM（“哈基克”）· 官方直连与海外无审查经典款</h4>
    <div class="channel-models">glm-5.3, 5.3-flash, 5.4 / [or]glm-5.2 / [or特价]glm-5.2, 4.7, 4.6</div>
    <p>玩家口中的“哈基克”，所有国模里跑 RP 综合表现最好！无前缀 <code>glm-5.3 / 5.4</code> 走智谱官方直连；另通过海外运营商节点带回了 RP 甜点神作 <code>5.2</code> 以及经典老款 <code>4.6 / 4.7</code>（<code>[or]</code> 与 <code>[or特价]</code>），走的都是国外运营商节点，没有安全审查！</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>正价 <code>[or]glm-5.2</code> 是 <strong>FP8</strong> 高精度，适合正经跑剧情；<code>[or特价]</code> 系列是 <strong>FP4</strong> 量化（也就是俗称的“降智”），价格便宜，适合日常闲聊，<strong>不建议跑长文本</strong>。官方直连款若长篇跑久偏浓或复读，换套预设即可明显改善。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">grok-4.6 / 4.7</span>
        <span class="channel-badge">高自由度</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量计费</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>xAI Grok · 直球推进派</h4>
    <div class="channel-models">grok-4.6 / grok-4.7</div>
    <p>兼容 OpenAI Chat 与 Response 接口。面对暧昧、亲密张力与大胆剧情比多数模型放得开，推剧情积极，同档价格也比较友好。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>文风偏直白奔放、细腻度一般，慢热磨情绪的文学风剧情更推荐 Claude。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">官方直连国模</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按量 / 阶梯</span>
        <span class="channel-stars" aria-label="推荐度4星">★★★★☆</span>
      </div>
    </div>
    <h4>DeepSeek / Kimi / Qwen / MiniMax / MiMo</h4>
    <div class="channel-models">deepseek-ai/DeepSeek-*（硅基官方 5 折） / deepseek-v4 / Kimi-K3.1-Pro / Qwen4-Max / MiniMax-M4 / mimo-v2.6-pro</div>
    <p>无前缀国模均为官方直连渠道（其中 <code>deepseek-ai/*</code> 对接硅基流动官方接口，价格仅为官方定价 5 折），速度快、不怎么抽风。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>相比 GLM，这批模型整体更偏正式与任务导向，更适合编程、分析、办公或对拟人感要求不高的低成本多刷。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <div class="channel-tag-group">
        <span class="channel-tag">[nv]</span>
      </div>
      <div class="channel-meta">
        <span class="channel-billing">按次计费</span>
        <span class="channel-stars" aria-label="推荐度3星">★★★☆☆</span>
      </div>
    </div>
    <h4>英伟达站长自建号池</h4>
    <div class="channel-models">[nv]glm-5.3-flash / [nv]kimi-k3.1-pro / [nv]minimax-m3.1-flash</div>
    <p>英伟达上游、站长自建号池，仅按象征性超低单次价格计费。</p>
    <p class="channel-caveat"><strong>⚠️ 注意：</strong>便宜但是<strong>能不能用全看运气</strong>（高峰期极易排队或超时），当福利玩具尝鲜即可，切勿用于主力存档。</p>
  </article>
</div>

### 🎨 生图、音乐与多模态专用模型

:::danger
**⚠️ 切勿把生图/音乐模型选为文字聊天模型！**

请仅在支持绘图、写歌或媒体的专用插件/工具中调用以下模型（尤其是带 `4k生图模型聊天勿用` 提示的型号）。在酒馆或普通聊天窗口选它们无法正常文字对话，且依然会按次计费。
:::

<div class="channel-grid">
  <article class="channel-card">
    <div class="channel-card-top">
      <span class="channel-tag">gpt-image-*</span>
      <span class="channel-billing">按次计费</span>
    </div>
    <h4>OpenAI GPT Image 与 [备用] 线路</h4>
    <div class="channel-models">gpt-image-2 / 2.5 / 2.6（flare, sunburst, -4k） / [备用]gpt-image-*</div>
    <p>OpenAI 生图与改图家族，涵盖常规型号、4K 高清变体及 <code>[备用]</code> 备用生图线路（具体单次价格以模型广场实时显示为准）。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <span class="channel-tag">jimeng / seedream</span>
      <span class="channel-billing">按次计费</span>
    </div>
    <h4>即梦 4.5 &amp; Seedream 5.0</h4>
    <div class="channel-models">jimeng-4.5 / seedream-5.0</div>
    <p>国产高质量创意绘图模型，中文提示词理解出色，适合角色立绘、插画与海报生成。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <span class="channel-tag">grok / banana</span>
      <span class="channel-billing">按次计费</span>
    </div>
    <h4>Grok Imagine 2.0 &amp; Nano Banana 2</h4>
    <div class="channel-models">grok-imagine-image-2.0 / nano-banana-2</div>
    <p>来自 xAI 与 Google 生态的快速风格化生图与视觉改图模型。</p>
  </article>

  <article class="channel-card">
    <div class="channel-card-top">
      <span class="channel-tag">suno / sd-2.0</span>
      <span class="channel-billing">按次计费</span>
    </div>
    <h4>Suno 音乐生成与高阶媒体</h4>
    <div class="channel-models">suno_music / sd-2.0-03</div>
    <p><code>suno_music</code> 供 Owlpost 等 AI 写歌功能调用；注意 <code>sd-2.0-03</code> 等高阶媒体模型单次定价明显更高，调用前请先查看模型广场实时单价并核对插件配置。</p>
  </article>
</div>

## 🚨 常见报错代码速查

绝大多数连不上、不回信的问题都藏在三处：**Base URL 末尾有没有带 `/v1`、密钥 `sk-` 有没有复制完整且无空格、模型名称有没有连同 `[渠道前缀]` 一起从列表拉取**。

<div class="error-triage-grid" aria-label="报错责任方快速分诊">
  <div class="error-triage-card error-triage-card-4xx">
    <strong>4xx · 请求侧报错（优先自查配置与余额）</strong>
    <p>通常是 API Key、账户/密钥余额、Base URL 漏写 <code>/v1</code>、手打错模型名、上下文超长或客户端开启了不兼容的参数。</p>
  </div>
  <div class="error-triage-card error-triage-card-5xx">
    <strong>5xx · 上游 / 网关侧报错（优先切渠道或入口）</strong>
    <p>通常是上游渠道临时过载维护、逆向/特价号池高峰拥挤，或当地跨境网络波动，切换同系列其他渠道前缀最有效。</p>
  </div>
</div>

:::color1
### 💡 重点必看：怎么一眼分清是不是“没钱了”？（401 与 403 的区别）

- **用【直购密钥】报 `401`**：直购密钥（非站内注册账号）在**余额用完时会直接提示 `401`**！遇到 `401` 请先去 [独立查账终端](https://balance-checker.yuyanjia.top) 粘贴密钥查一下剩余额度。
- **报 `403` 且带有 `🔮` 图标**：说明是**你自己的账户余额或令牌额度没钱了** → 去控制台「钱包管理」充值，并检查「令牌管理」是否开启了「无限额度」。
- **报 `403` 但没有 `🔮` 图标**：说明是**上游渠道号池的密钥没钱了**（不是你的账户没钱！） → 直接换一个渠道前缀先用，等站长后台补货处理就好。
:::

:::warning
### 🛡️ Gemini 报错必看：关于“甲”（安全审查）与 400 敏感词误判

- **4 系多次加甲，如今审查已严于 Claude**：老玩家印象里 Gemini 曾是“御三家”中甲最薄的，但自从 4 系上线并经历官方多轮收紧后，如今的整体安全审查其实已经比 Claude 更严，不再是以前百无禁忌的状态了。
- **认准 `VT` 与 `AIS` 两条主流路线，`AIS` 更容易误判**：市面上的渠道前缀虽多，主流路线大多源自谷歌商业云 **Vertex（VT）** 或开发者平台 **AI Studio（AIS）**。其中 AIS 面向全球免费与个人开发者，自带一道极为严苛的前置词库审查，经常把毫不相干的日常词误判为敏感词直接拦下；相比之下，VT 路线的尺度会温和不少。典型报错原文为：
  `400：你提交的提示词(Prompt) 被 Google AI Studio 内容安全系统判定为“含有敏感词汇”，触发了其《生成式AI违禁使用政策》。`
- **未必和 🚗 有关，不改内容原地重 roll 无效**：撞上这类报错有时和是否涉及 🚗 完全无关，纯粹是上下文里某个普通字眼踩中了词库。因为请求在送达模型前就已经被直接退回，**一字不改地原地重 roll 只会无限复读报错**——必须修改或分段删减刚发送的内容来揪出触发词，或者临时切去 VT 路线的渠道绕开。
:::

<div class="error-code-grid">
  <article class="error-code-card error-code-4xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">400</span>
        <h4>参数格式错误 / 敏感词安全拦截</h4>
      </div>
      <span class="error-code-side">请求侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span>① 客户端传了渠道不支持的参数、请求格式有误或协议不匹配；② 触发上游前置词库拦截（最常见于 Gemini 的 AIS 路线提示“含有敏感词汇”，哪怕正常剧情也可能因个别普通词误触发）。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>参数问题请核对带方括号的完整模型名并关闭不兼容开关；<strong>若是敏感词拦截，原地重 roll 无效，需修改或分段删减输入内容排查触发词</strong>，或换用 VT 路线渠道。</div>
  </article>

  <article class="error-code-card error-code-4xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">401</span>
        <h4>鉴权失败 / 直购密钥余额耗尽</h4>
      </div>
      <span class="error-code-side">请求侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span><strong>特别说明：直购密钥没钱了会提示 401！</strong> 其余情况为密钥漏复制字符、首尾多空格、令牌被禁用或误把兑换码填进了密钥栏。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>直购密钥用户先去 <a href="https://balance-checker.yuyanjia.top" target="_blank" rel="noreferrer">独立查账终端</a> 查余额；注册账号用户去「令牌管理」重新完整复制 <code>sk-</code> 密钥。</div>
  </article>

  <article class="error-code-card error-code-4xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">402</span>
        <h4>余额或配额不足</h4>
      </div>
      <span class="error-code-side">请求侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span>标准计费余额不足状态码（注：本站余额耗尽更常表现为账号报 <code>403</code> 或直购密钥报 <code>401</code>）。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>前往「钱包管理」充值（直购密钥查独立查账终端），并确认令牌已勾选「无限额度」。</div>
  </article>

  <article class="error-code-card error-code-4xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">403</span>
        <h4>账户没钱（🔮）或上游密钥耗尽</h4>
      </div>
      <span class="error-code-side">请求侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span>一般是没钱了，分两种情况：① 报错显示 <strong>🔮</strong> 代表<strong>你自己的账户或令牌没钱了</strong>；② 没有 <strong>🔮</strong> 代表<strong>上游渠道密钥没钱了</strong>（或分组无该模型权限）。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>有 <strong>🔮</strong>：去钱包充值并确认令牌勾选「无限额度」；无 <strong>🔮</strong>：不是你的问题，换个渠道前缀继续用，等后台补货处理就好。</div>
  </article>

  <article class="error-code-card error-code-4xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">404</span>
        <h4>接口路径或模型不存在</h4>
      </div>
      <span class="error-code-side">请求侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span>Base URL 末尾漏写了 <code>/v1</code>、接口地址拼错，或手打模型名漏了括号前缀/模型已下架。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>确认地址为 <code>https://api.yuyanjia.top/v1</code>（或北京备用 <code>https://82.156.90.32:3010/v1</code>），并在客户端点击「拉取/刷新模型列表」直接点选。</div>
  </article>

  <article class="error-code-card error-code-4xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">408</span>
        <h4>请求超时</h4>
      </div>
      <span class="error-code-side">请求侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span>本地网络抖动、思考模型（<code>-thinking</code>）推理耗时较长，或客户端超时上限设得太短。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>开启流式传输（Stream），调大客户端超时时间，适当精简过长历史记录，或切换香港/北京入口。</div>
  </article>

  <article class="error-code-card error-code-4xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">413</span>
        <h4>请求体过大</h4>
      </div>
      <span class="error-code-side">请求侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span>聊天历史 + 世界书上下文体积过大，或附带上传的图片/文件超出了上游大小限制。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>压缩上传图片体积，裁剪过早的聊天楼层，或总结剧情后开新档。</div>
  </article>

  <article class="error-code-card error-code-4xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">422</span>
        <h4>参数语义无法处理</h4>
      </div>
      <span class="error-code-side">请求侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span>JSON 语法合法，但请求中包含该渠道不支持的功能字段（如特定工具调用或自定义推理参数）。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>关闭客户端里不兼容的工具调用/实验开关，或切换到官方正向渠道。</div>
  </article>

  <article class="error-code-card error-code-4xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">429</span>
        <h4>请求过于频繁 / 渠道限流</h4>
      </div>
      <span class="error-code-side">请求侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span>触发并发/频率限制，或高峰期上游号池（尤其是特价/逆向小号池）排队拥挤。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>停 10~30 秒再发（不要狂点连刷），或直接切换到同系列其他渠道前缀。</div>
  </article>

  <article class="error-code-card error-code-5xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">500</span>
        <h4>服务端内部错误</h4>
      </div>
      <span class="error-code-side">上游侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span>中转网关或上游供应商内部偶发异常（逆向渠道抽风时较常见）。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>先重试一次或切其他备用渠道前缀；若多个正向渠道持续报 500，请带报错截图到 API 用户专享群反馈。</div>
  </article>

  <article class="error-code-card error-code-5xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">501</span>
        <h4>接口未实现 / 协议不支持</h4>
      </div>
      <span class="error-code-side">上游侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span>客户端调用了该渠道不支持的非标端点（例如 <code>/v1/responses/compact</code>）。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>将客户端请求协议切回标准 OpenAI Chat Completions（<code>/v1/chat/completions</code>）或关闭对应实验选项。</div>
  </article>

  <article class="error-code-card error-code-5xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">502</span>
        <h4>网关连接上游失败</h4>
      </div>
      <span class="error-code-side">上游侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span>上游节点瞬时断连、重启，或跨境链路波动导致网关未能拿到有效响应。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>换一条渠道前缀，或在香港主站与北京备用 URL 之间切换后重试。</div>
  </article>

  <article class="error-code-card error-code-5xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">503</span>
        <h4>服务暂时不可用</h4>
      </div>
      <span class="error-code-side">上游侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span>上游服务器过载维护，或小号池内所有可用账号暂时占满。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>稍等片刻再试，或切去容量更大的主力渠道（如 <code>[MAXCC]</code>、<code>[enterprise]</code>、无前缀直连模型）。</div>
  </article>

  <article class="error-code-card error-code-5xx">
    <div class="error-code-head">
      <div class="error-code-title">
        <span class="error-code-num">504</span>
        <h4>网关等待上游超时</h4>
      </div>
      <span class="error-code-side">上游侧</span>
    </div>
    <div class="error-code-box"><span class="error-tag-cause">原因</span>超长上下文或深度思考任务首字返回过慢，或非流式请求长时间卡住被网关断开。</div>
    <div class="error-code-box error-code-box-fix"><span class="error-tag-fix">解决</span>务必开启流式输出（Stream），缩短单次超长提示词，或换响应更快的 Flash / Sonnet 型号。</div>
  </article>
</div>

## 📝 站长碎碎念（必看！）

<section class="operator-notes" aria-label="站长使用建议与售后说明">
  <div class="operator-quick-grid">
    <article class="operator-card operator-card-stock">
      <header class="operator-card-head">
        <span class="operator-card-number">01</span>
        <div><small>关于备货</small><h4>先充十块试用</h4></div>
      </header>
      <p>API 站有香港主站和北京备用两个入口。大部分人先用主站；个别地区网络抽风，再切备用。</p>
      <strong>觉得稳、用得顺手以后再慢慢充，别一上来就囤太多。</strong>
    </article>
    <article class="operator-card operator-card-speed">
      <header class="operator-card-head">
        <span class="operator-card-number">02</span>
        <div><small>关于速度</small><h4>主站优先，备用兜底</h4></div>
      </header>
      <p>入口拆成两种走法，是为了让不同地区都有能用的选择。大部分时候比较顺畅，但当地网络情况没法完全保证。</p>
      <strong>老规矩：先试用，再囤货。</strong>
    </article>
  </div>
  <article class="operator-card operator-card-degrade">
    <header class="operator-card-head operator-card-head-wide">
      <span class="operator-card-number">03</span>
      <div><small>关于模型状态</small><h4>降智和“掺水”不是一回事</h4></div>
      <strong>一次回复变差，不能直接判定被换了模型</strong>
    </header>
    <p class="operator-lead">从玩家体感来说，新模型刚发布的第一周往往最聪明。之后随着使用人数变多、算力分散，服务端资料和策略也持续调整，表现可能慢慢回落。大家说的“资料库污染”，就是在形容资料和反馈混入噪声后，模型越来越爱写八股文、套固定模板的感觉。</p>
    <div class="degrade-flow" aria-label="模型状态容易变化的三个阶段">
      <div><span>发布首周</span><strong>通常最惊艳</strong><small>资源相对集中，模型的新鲜感最强</small></div>
      <div><span>每天高峰</span><strong>可能临时变笨</strong><small>同时使用的人太多，算力被摊开</small></div>
      <div><span>换代之前</span><strong>旧模型容易波动</strong><small>格式、记忆和文风问题会更明显</small></div>
    </div>
    <div class="degrade-symptoms">
      <strong>常见表现</strong>
      <ul>
        <li>原本守得好好的格式突然疯狂掉</li>
        <li>不读人物卡和世界书，前后设定对不上</li>
        <li>反复使用同一套句子，八股味越来越重</li>
        <li>上下文接不住，甚至开始胡言乱语</li>
      </ul>
      <p>可以换个时间、重新开一段对话，或切备用渠道对比。别只凭一次回复就急着下结论。</p>
    </div>
    <div class="degrade-compare">
      <section class="degrade-definition degrade-definition-soft">
        <span>降智</span>
        <strong>还是原来的员工，只是状态变差</strong>
        <p>可能是当天太忙、算力紧张，或者公司调整了它的工作方式。</p>
      </section>
      <section class="degrade-definition degrade-definition-watered">
        <span>掺水</span>
        <strong>标牌没变，背后却长期换了员工</strong>
        <p>例如换成别的模型，或把不同模型混在一起轮流回信。</p>
      </section>
    </div>
    <aside class="degrade-evidence">
      <div><span>别这样测</span><strong>直接问模型“你是谁”</strong><p>模型通常看不到后台真实版本，只会根据提示词猜。注入一句身份说明，它就可能照着回答。</p></div>
      <div><span>更有参考价值</span><strong>看报错、限流与道歉信息</strong><p>如果挂着 A 模型的名字，却在不同时段反复出现只有 B 渠道才有的提示，才更接近“石锤”。</p></div>
    </aside>
  </article>
  <article class="operator-card operator-card-support">
    <header class="operator-card-head operator-card-head-wide">
      <span class="operator-card-number">04</span>
      <div><small>关于售后</small><h4>驴不是 24 小时客服团队</h4></div>
    </header>
    <p class="operator-lead">本杰驴的站子看起来花里胡哨，是因为驴在成为文游打工人之前做的是品牌策划。预言家 TV 旗下的游戏和网站，都是驴一个人在运营维护，并没有成熟的商业化团队。</p>
    <p>群里的管理员也是为爱发电的老玩家，没有后台权限，更不是 24 小时在线的专业客服。大家可以这样分工：</p>
    <div class="support-routes">
      <section>
        <span>先问老玩家</span>
        <strong>基础配置问题</strong>
        <p>Base URL 怎么填、密钥放哪里、怎么拉取模型，可以先看教程或在群里求助。</p>
      </section>
      <section>
        <span>直接找本杰驴</span>
        <strong>充值、退款和疑难报错</strong>
        <p>充值没到账、退款、异常扣费、反复报错等问题，管理员没有权限处理。</p>
      </section>
    </div>
    <footer class="support-checklist"><span>来找驴时请带上</span><strong>报错截图 · 发生时间 · 模型完整名称 · 使用渠道</strong><p>完整 API Key 不要发在群里，先把自己的魔法钥匙收好。🫡</p></footer>
  </article>
</section>
