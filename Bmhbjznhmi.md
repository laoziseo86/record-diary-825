seo优化排行编程
<h2>seo优化排行编程</h2><p>在网站运营中，一个常见的问题是：当用户搜索“seo优化排行编程”时，他们到底想了解什么？从搜索行为看，这类用户多半不是单纯想找一份“SEO工具排名表”，而是希望掌握一种方法——通过编程手段，对网站进行系统性的SEO优化，并能够量化监测优化效果，进而提升网站在搜索引擎中的排名。他们可能是开发者、站长或SEO从业者，正面临手动优化效率低、数据分散、无法持续追踪排名变化等痛点。</p><p>解决这个问题的核心，不在于背诵一堆“排名第一”的工具名称，而在于建立一套可落地的、基于编程的SEO优化与排名监控体系。下面从三个层面展开：数据采集、自动化优化、以及结果验证。</p><h2>编程如何介入SEO排行的数据采集</h2><p>传统SEO优化依赖人工查看搜索结果页，效率低且易出错。编程可以解决这一痛点。例如，使用Python编写爬虫脚本，调用搜索引擎的API（如Google Custom Search API）或利用第三方库（如`requests`、`BeautifulSoup`）模拟搜索请求，获取特定关键词下的域名排名。但需要特别留意：直接模拟搜索可能触发反爬机制，因此更稳妥的做法是使用官方API，或采用有频率限制的爬取策略，并遵循目标网站的robots.txt协议。</p><p>采集到的数据应结构化存储，比如存入SQLite或MySQL数据库，记录关键词、排名位置、时间戳、URL等字段。这样，你就能绘制出排名随时间变化的曲线，判断优化策略是否有效。一个典型的脚本逻辑是：定时（如每天一次）获取关键词列表的排名，与历史数据对比，自动生成“上升”“下降”“不变”的报表，并通过邮件或钉钉机器人推送给运营人员。</p><h2>用编程实现SEO优化的自动化动作</h2><p>编程不仅能监控排名，还能直接参与优化。具体场景包括：</p><p>1. 自动生成和更新Meta标签。 对于内容量大的网站，手工为每篇文章编写标题和描述不现实。可以用脚本读取文章正文，基于TF-IDF算法提取核心关键词，自动生成符合长度限制的title和meta description，再批量写入数据库或模板文件。例如，在Django或Flask项目中，通过模型信号（Signal）在文章发布时自动触发这一逻辑。</p><p>2. 检查并修复技术性SEO问题。 编程可以扫描全站链接，识别404页面、重定向链过长、图片缺少alt属性、H1标签缺失等问题。使用`sitemap`生成器（如Python的`sitemapgen`）动态生成XML站点地图，并在robots.txt中正确引用。这些技术细节对搜索引擎抓取和索引至关重要。</p><p>3. 结构化数据标记的批量注入。 利用`json-ld`格式为文章、产品、FAQ页面添加Schema标记。编程可以从数据库读取实体信息，动态生成JSON-LD代码，注入到页面模板中。这有助于搜索引擎理解页面内容，从而在搜索结果中获得富媒体摘要（Rich Snippets），间接提升点击率。</p><h2>验证编程优化的效果：排名与流量联动</h2><p>任何优化动作都需要验证。除了监控关键词排名，还应将排名数据与网站分析工具（如GA4、百度统计）的流量数据关联。编程可以写一个数据管道：从Google Search Console API拉取曝光、点击、平均位置数据，与本地排名库合并，计算每个关键词的点击率（CTR）变化。若发现排名上升但CTR下降，可能说明标题或描述不够吸引人，需要调整文案。</p><p>更进一步，可以引入简单的统计模型，比如计算排名变化与流量变化之间的相关系数。如果相关系数接近1，说明你的编程优化确实对流量产生了正面影响。反之，如果排名上升但流量未变，则需检查是否有“幽灵排名”现象（即排名数据来自未索引的页面）。</p><p>此外，编程还能帮助A/B测试不同的优化策略。例如，将网站页面随机分为两组，一组使用自动生成的Meta标签，另一组使用手工优化版本，运行两周后比较两组的平均排名和CTR，从而判断哪种方式更优。</p><h2>避免常见误区：编程不是万能药</h2><p>需要强调的是，编程工具只能辅助决策，不能替代高质量内容。搜索引擎的核心算法（如Google的Panda和Penguin）会惩罚低质内容和过度优化行为。因此，在编写爬虫或自动化脚本时，必须遵守以下原则：</p><p>· 控制请求频率，不造成服务器负担；</p><p>· 只采集公开数据，不突破登录权限；</p><p>· 定期检查脚本运行日志，及时修复因网站改版导致的报错。</p><p>编程优化的真正价值在于，让你从重复性劳动中解放出来，把更多精力放在内容策略和用户体验上。当你能快速获得排名数据、自动修复技术问题、验证优化效果时，你就拥有了一个可持续迭代的SEO系统。</p><p>最终，所谓“seo优化排行编程”，并不是指某种特定的编程语言或工具，而是一种思维方式：用代码去量化、监控、自动化SEO流程，让网站排名提升从“凭感觉”变为“看数据”。如果你能构建起这样一套系统，那么排名上升只是时间问题。</p>
<h3>人民日报评上海出租车新政</h3><br>
<p>人均GDP超10万元，意味着什么<br> | 来源：http://www.m.jhcq.asia/Article/details/2884902.SHtmL<br></p>
<h3>一年轻校友不幸离世，香港中文大学深圳经管学院发声</h3><br>
<p>海地教训在前，美国和古巴都站在危险的十字路口<br> | 来源：http://www.m.jhcq.asia/Article/details/6647764.SHtmL<br></p>
<h3>外交部：中方已敦促美方不得推动芯片法案落地生效</h3><br>
<p>商务部回应美拟签署《2026年出口管制现代化法案》：必将坚决反制<br> | 来源：http://www.m.jhcq.asia/Article/details/1441438.SHtmL<br></p>
<h3>京东公布年终奖计划，绩效A+员工获12倍月薪</h3><br>
<p>“把这么尖锐的问题抛给高中生”？广州一作文题引热议<br> | 来源：http://www.m.jhcq.asia/Article/details/5947977.SHtmL<br></p>
<h3>骗了700万人的视频，作者被抓了</h3><br>
<p>华为智驾每月499元，理想L2坚持不另收费，智驾订阅能落地吗？<br> | 来源：http://www.m.jhcq.asia/Article/details/7763809.SHtmL<br></p>
<h3>拟罚530万，好想来背后的王氏父子：儿子掌舵，父亲供货</h3><br>
<p>外交部：日方有关行径公然践踏人类良知 必然会遭到各国共同抵制<br> | 来源：http://www.m.jhcq.asia/Article/details/3916873.SHtmL<br></p>
<h3>浙江宣传：搞好股市也是捂好千家万户的钱袋子</h3><br>
<p>12月25日起油价下调：92号汽油每升降0.21元、95号降0.22元，加满50升油箱少花约10.5元<br> | 来源：http://www.m.jhcq.asia/Article/details/7964783.SHtmL<br></p>
<h3>山西新绛化工厂爆炸后续：昨日通报5人失联、1人轻伤，老板等3人被控制，周边三村1000多人转移</h3><br>
<p>中美贸易休战再延6个月，商务部昨日确认：原定明年1月10日到期的安排延至7月10日<br> | 来源：http://www.m.jhcq.asia/Article/details/1099806.SHtmL<br></p>
<h3>中办、国办发通知：元旦春节养老金、失业保险金按时足额发，有条件地方可提前发救助金，严治欠薪</h3><br>
<p>上海打车变慢引热议：平均接驾约15分钟、比上周增28%，平台增运力，春节前再投约1万辆出租车<br> | 来源：http://www.m.jhcq.asia/Article/details/2705496.SHtmL<br></p>
<h3>七部门护航民营经济出30项举措：禁以罚代管、乱收费，突发困难中小企业可申请缓缴社保费</h3><br>
<p>昨日A股反弹，沪指涨0.14%报3583.72点，创业板指涨0.48%，成交1.2万亿元年内新低<br> | 来源：http://www.m.jhcq.asia/Article/details/6515300.SHtmL<br></p>
<h3>今日香港陆路出境迎高峰：入境处预计约76.9万人次出境，罗湖、落马洲支线、深圳湾口岸最繁忙</h3><br>
<p>我国交通运输部昨日宣布在台湾以东巡航执法：台海巡部门称，过往商船可不回应中方船舶呼叫<br> | 来源：http://www.m.jhcq.asia/Article/details/4604484.SHtmL<br></p>
<h3>俄乌圣诞停火今日持续，48小时停火覆盖全线，特朗普称这是开战近5年来首次圣诞停火</h3><br>
<p>韩媒：韩国大法院昨日终审维持尹锡悦政治资金案无罪，其内乱案终身监禁上诉明年1月26日宣判<br> | 来源：http://www.m.jhcq.asia/Article/details/0833258.SHtmL<br></p>
<h3>外媒：新加坡一巴士前晚连撞45辆车致21人受伤，司机被警方击毙，警方称暂无恐怖关联证据</h3><br>
<p>C罗昨日点射打入生涯第992球，雅得胜3比1胜吉达国民夺沙特超级杯，他收获第38冠<br> | 来源：http://www.m.jhcq.asia/Article/details/5578356.SHtmL<br></p>
<h3>游客在距离市区约30公里的泸州东站下车后建议更改站名，官方答复</h3><br>
<p>“泸州东”不在泸州市区？你还遇到过哪些“名在市、站在县”的高铁站<br> | 来源：http://www.m.jhcq.asia/Article/details/0247730.SHtmL<br></p>
<h3>超30家药企长期行贿，涉案1.84亿！河北医科大学第二医院回应：正配合监管部门开展工作</h3><br>
<p>十大券商看后市｜A股短期胜率和赔率均提升，保持信心和冷静<br> | 来源：http://www.m.jhcq.asia/Article/details/8064602.SHtmL<br></p>
<h3>外交部：散播人工智能威胁叙事不符合任何一方益</h3><br>
<p>国家卫健委：我国人口大国基本面没有变<br> | 来源：http://www.m.jhcq.asia/Article/details/5908591.SHtmL<br></p>
<h3>马上评｜一车人都买错票？高铁站还是名副其实的好</h3><br>
<p>财晓得｜一年花掉3126亿！猫猫狗狗这碗饭，市场有多大？<br> | 来源：http://www.m.jhcq.asia/Article/details/2736992.SHtmL<br></p>
<h3>马上评｜赢了就是赢了？HYROX要守住体面和健康底线</h3><br>
<p>“胖东来新员工实行四年合同制”冲上热搜，律师：若企业单方决定不续签，需依法向劳动者支付补偿金<br> | 来源：http://www.m.jhcq.asia/Article/details/6330120.SHtmL<br></p>
<h3>媒体刊文：求职背调不可越界失序，背调机构不应是“裁判者”</h3><br>
<p>国家卫健委：支持社区、用人单位举办托育服务机构<br> | 来源：http://www.m.jhcq.asia/Article/details/2668519.SHtmL<br></p>
<h3>双一流硕士求职败给专科起点，媒体：别让“第一学历”锁死奋斗者出路</h3><br>
<p>马上评｜名校硕博士到中西部中学从教，真正该关注的是什么<br> | 来源：http://www.m.jhcq.asia/Article/details/5967313.SHtmL<br></p>
<h3>八部门：推广家庭服务机器人、健康监测、智能照护等适老化产品</h3><br>
<p>成都一辆越野车从高架上坠落，警方通报：涉事司机已死亡<br> | 来源：http://www.m.jhcq.asia/Article/details/2375078.SHtmL<br></p>
<h3>上海楼市“金九”成色足：二手房13天网签已破万套，新盘陆续收回折扣</h3><br>
<p>A股持续震荡，韧性从何而来？五大券商首席发声：多重积极因素已形成支撑<br> | 来源：http://www.m.jhcq.asia/Article/details/6883395.SHtmL<br></p>
<h3>9 名员工、不到 500 名学员，这家投资教育机构冲刺美股</h3><br>
<p>球囊龙头博迈医疗IPO：近九成集采项目年内到期，拟募资12亿大扩产<br> | 来源：http://www.m.jhcq.asia/Article/details/8304356.SHtmL<br></p>
<h3>全球首个脑机接口医疗器械标准落地，国内产业迈入规范化黄金期</h3><br>
<p>“20CM”涨停，科创板又出明星次新股？<br> | 来源：http://www.m.jhcq.asia/Article/details/1640752.SHtmL<br></p>
<h3>下载破亿，字节在短剧继续卷，新APP冲到全球第7</h3><br>
<p>野人先生创始人曾是“罗永浩粉丝”？年销30亿，被吐槽“难吃”<br> | 来源：http://www.m.jhcq.asia/Article/details/1251076.SHtmL<br></p>
<h3>HYROX又意外出圈，而背后的万达已套现2.5亿离场</h3><br>
<p>全国一张网，新一轮城市算力“卡位战”打响<br> | 来源：http://www.m.jhcq.asia/Article/details/4514579.SHtmL<br></p>
<h3>准万亿城市，要造一个新支柱</h3><br>
<p>恩格斯停顿的本质是“社会肌少性肥胖”<br> | 来源：http://www.m.jhcq.asia/Article/details/3414675.SHtmL<br></p>
<h3>当万店不再是护城河，新茶饮的规模时代落幕了吗？</h3><br>
<p>基金代销之变：2万亿蚂蚁与沉默的银行<br> | 来源：http://www.m.jhcq.asia/Article/details/1936427.SHtmL<br></p>
<h3>折价18%引入PCB巨头，莱新材在下一盘什么棋？</h3><br>
<p>储能踩刹车，谁是赢家谁是输家<br> | 来源：http://www.m.jhcq.asia/Article/details/5066244.SHtmL<br></p>
<h3>被罗永浩点名“难吃”后，野人先生为何选择沉默？</h3><br>
<p>MIT重磅报告：当AI能完成MIT的几乎任何作业，大学教育该如何调整？<br> | 来源：http://www.m.jhcq.asia/Article/details/4741482.SHtmL<br></p>
<h3>中国算力第一省，为什么是它？</h3><br>
<p>AI风口之下，明星们又想“挤上”牌桌了<br> | 来源：http://www.m.jhcq.asia/Article/details/3934704.SHtmL<br></p>
<h3>昼夜小酒馆离场，吕良为什么做不出酒水界“茶颜悦色”？</h3><br>
<p>当卖货成主业，Keep的双重错位<br> | 来源：http://www.m.jhcq.asia/Article/details/7386566.SHtmL<br></p>
<h3>人形机器人赛道“黑马”成立不满一年，拿下超5亿元融资</h3><br>
<p>可灵，“全村的希望”腹背受敌<br> | 来源：http://www.m.jhcq.asia/Article/details/1789472.SHtmL<br></p>
<h3>百度亲儿子改名，要跟抖音抢直播生意</h3><br>
<p>债券和股票融资在社融增量占比已超过贷款<br> | 来源：http://www.m.jhcq.asia/Article/details/9269269.SHtmL<br></p>
<h3>从「流量依赖」到「信任复」，跨境电商的下一个增长公式是什么？｜超级会氪厅</h3><br>
<p>连跌10日，国产GPU沐曦股份本周迎来超千万股解禁<br> | 来源：http://www.m.jhcq.asia/Article/details/4262818.SHtmL<br></p>
<h3>安徽，又吃到长三角红了</h3><br>
<p>河北这家百亿新能源独角兽，刚被A股公司买走了<br> | 来源：http://www.m.jhcq.asia/Article/details/3612743.SHtmL<br></p>
<h3>OpenAI按下竞速暂停键：大模型退烧，企业 AI进入结果验收时代</h3><br>
<p>出国重启人生仍然是一件值得尝试的冒险<br> | 来源：http://www.m.jhcq.asia/Article/details/5665423.SHtmL<br></p>
<h3>今天又遇到一个如有神迹般的朝霞</h3><br>
<p>杭州6平米极限布置思路：只花了250就把6平米的房间打造成了自己理想的居住空间<br> | 来源：http://www.m.jhcq.asia/Article/details/5343172.SHtmL<br></p>
<h3>同学腌泡菜引来了国外特工差点搞成国际大案</h3><br>
<p>诺奖赔率榜“冷门作家”最全盘点与介绍——让你一口气了解46位未曾听说过的诺奖竞争者<br> | 来源：http://www.m.jhcq.asia/Article/details/9575895.SHtmL<br></p>
<h3>我收到加拿大永居PR邀请啦🇨🇦</h3><br>
<p>为自己做了那么多顿饭，感觉好浪漫～<br> | 来源：http://www.m.jhcq.asia/Article/details/5960830.SHtmL<br></p>
<h3>现在教的学生都是天使宝宝来的</h3><br>
<p>夜晚在手帐里和自己独处<br> | 来源：http://www.m.jhcq.asia/Article/details/9359789.SHtmL<br></p>
<h3>阴雨天、雾气、森林、傍晚、无人别墅区——雨季的济州岛徒步之旅</h3><br>
<p>两套便宜秋装➕两条可做内搭的雪纺裙（日常更新ing<br> | 来源：http://www.m.jhcq.asia/Article/details/9670303.SHtmL<br></p>
<h3>才知道郑佩佩去世后捐赠了大脑</h3><br>
<p>花了两小时打造，朋友直接做成封面<br> | 来源：http://www.m.jhcq.asia/Article/details/4122932.SHtmL<br></p>
<h3>木芙蓉花，有人知道吗</h3><br>
<p>📝关于使用AI做英语教练的一些心得<br> | 来源：http://www.m.jhcq.asia/Article/details/1050885.SHtmL<br></p>
<h3>被今天的朝霞惊艳到了</h3><br>
<p>整理了一份"叙诡入门书单"，按震撼程度排序<br> | 来源：http://www.m.jhcq.asia/Article/details/5090263.SHtmL<br></p>
<h3>文学史上。。最著名的雨。。。是哪场</h3><br>
<p>从一首诗里突然get到他人的魅力都是来源于自己的欲望<br> | 来源：http://www.m.jhcq.asia/Article/details/7417019.SHtmL<br></p>
<h3>古城是烟火之地，生活之所。</h3><br>
<p>我将永远爱游泳，游泳将永远是我的最爱。<br> | 来源：http://www.m.jhcq.asia/Article/details/3546499.SHtmL<br></p>
<h3>几个月前救的落水小猫，带着小伙伴找上门</h3><br>
<p>热心帮同事解决臭味问题，结果发现臭味源自我<br> | 来源：http://www.m.jhcq.asia/Article/details/5176545.SHtmL<br></p>
<h3>我看见两朵一样的云</h3><br>
<p>猪猪侠之英雄猪少年<br> | 来源：http://www.m.jhcq.asia/Article/details/2528608.SHtmL<br></p>
<h3>一边挨骂一边狂卖60亿</h3><br>
<p>网红月饼1天卖出4万个<br> | 来源：http://www.m.jhcq.asia/Article/details/8370357.SHtmL<br></p>
<h3>店员将头屑狂撒披萨上</h3><br>
<p>抖音婚介博主 拐卖妇女<br> | 来源：http://www.m.jhcq.asia/Article/details/1325228.SHtmL<br></p>
<h3>近20省公布社保新基数</h3><br>
<p>落水失踪11天奇迹生还<br> | 来源：http://www.m.jhcq.asia/Article/details/0711112.SHtmL<br></p>
<h3>青岛火灾事故 提级调查</h3><br>
<p>龟速行驶是违法行为<br> | 来源：http://www.m.jhcq.asia/Article/details/0757632.SHtmL<br></p>
<h3>当代艺术家梁绍基去世</h3><br>
<p>3千一针的"尸皮针"火了<br> | 来源：http://www.m.jhcq.asia/Article/details/6531115.SHtmL<br></p>
<h3>今年最后一次长庚伴月</h3><br>
<p>五指山实施五停一关<br> | 来源：http://www.m.jhcq.asia/Article/details/2723783.SHtmL<br></p>
<h3>亚朵用"政委"命名岗位</h3><br>
<p>幼儿园晚上突然倒闭了<br> | 来源：http://www.m.jhcq.asia/Article/details/0362870.SHtmL<br></p>
<h3>15元羊肉大串吃出鸭肉</h3><br>
<p>医学本科和硕士将扩招<br> | 来源：http://www.m.jhcq.asia/Article/details/0171806.SHtmL<br></p>
<h3>看病不用反复拍片化验</h3><br>
<p>大学生代扔大件旧家具<br> | 来源：http://www.m.jhcq.asia/Article/details/6006185.SHtmL<br></p>
<h3>日本机场 拖车客机相撞</h3><br>
<p>喊服务员阿姨被霸凌<br> | 来源：http://www.m.jhcq.asia/Article/details/5381918.SHtmL<br></p>
<h3>燃油车为何卖不动了</h3><br>
<p>两款充电宝被紧急召回<br> | 来源：http://www.m.jhcq.asia/Article/details/3967087.SHtmL<br></p>
<h3>英国三地首席大臣会晤</h3><br>
<p>俄对乌发动大规模空袭<br> | 来源：http://www.m.jhcq.asia/Article/details/9042277.SHtmL<br></p>
<h3>公职人员醉驾撞死夫妻</h3><br>
<p>建前首富拟套现超2亿<br> | 来源：http://www.m.jhcq.asia/Article/details/4653973.SHtmL<br></p>
<h3>越野车高架坠落1死1伤</h3><br>
<p>中国小将西班牙捧杯<br> | 来源：http://www.m.jhcq.asia/Article/details/6828506.SHtmL<br></p>
<h3>60岁渔民落水11天突然回家</h3><br>
<p>男子出轨后成植物人索赔38万<br> | 来源：http://www.m.jhcq.asia/Article/details/0342284.SHtmL<br></p>
<h3>专升本被拒 前5轮面试皆绿灯</h3><br>
<p>越野车高架上坠落致1死<br> | 来源：http://www.m.jhcq.asia/Article/details/1378947.SHtmL<br></p>
<h3>眉山小区宠物狗失控咬伤多人</h3><br>
<p>入住酒店半夜蟑螂爬脸被惊醒<br> | 来源：http://www.m.jhcq.asia/Article/details/8892549.SHtmL<br></p>
<h3>中小学硕博教师已超86万人</h3><br>
<p>贵州一水库冒黄泥浆官方通报<br> | 来源：http://www.m.jhcq.asia/Article/details/8516589.SHtmL<br></p>
<h3>女子离世9名亲戚争遗产</h3><br>
<p>七旬夫妻遭马蜂群围攻进ICU<br> | 来源：http://www.m.jhcq.asia/Article/details/9962827.SHtmL<br></p>
<h3>女婴月子中心无呼吸送医死亡</h3><br>
<p>被蝙蝠撞脸连夜打狂犬疫苗<br> | 来源：http://www.m.jhcq.asia/Article/details/7584906.SHtmL<br></p>
<h3>货架上连续两天多出瓶奶</h3><br>
<p>泰僧侣女伴资产达2.15亿泰铢<br> | 来源：http://www.m.jhcq.asia/Article/details/2051617.SHtmL<br></p>
<h3>女子遭丈夫和邻居性侵后身亡</h3><br>
<p>教师节景区免票优惠引争议<br> | 来源：http://www.m.jhcq.asia/Article/details/3058975.SHtmL<br></p>
<h3>女子翻出行驶轿车车窗并跳下</h3><br>
<p>网红铁头退庭时辱骂法庭<br> | 来源：http://www.m.jhcq.asia/Article/details/1348911.SHtmL<br></p>
<h3>抠脚不洗手右腿肿成“猪蹄”</h3><br>
<p>“梅姨”微信朋友圈曝光<br> | 来源：http://www.m.jhcq.asia/Article/details/3460310.SHtmL<br></p>
<h3>医生建议多吃肉少喝汤</h3><br>
<p>重案六组：消失的警号<br> | 来源：http://www.m.jhcq.asia/Article/details/6104244.SHtmL<br></p>
<h3>1791年、英国数学家查尔斯·巴贝奇出生</h3><br>
<p>1837年、美国海军特级上将乔治·杜威出生<br> | 来源：http://www.m.jhcq.asia/Article/details/4322318.SHtmL<br></p>
<h3>1891年、美国作家亨·米勒出生</h3><br>
<p>1893年、中华人民共和国伟大领袖毛泽东诞辰<br> | 来源：http://www.m.jhcq.asia/Article/details/0349916.SHtmL<br></p>
<h3>1898年、居里夫人发现镭</h3><br>
<p>1916年、蔡元培就任国立北京大学校长<br> | 来源：http://www.m.jhcq.asia/Article/details/1067116.SHtmL<br></p>
<h3>1941年、第二次世界大战中，美国宣布马尼拉是不设防城市</h3><br>
<p>1943年、中国书法家沈鸿根出生<br> | 来源：http://www.m.jhcq.asia/Article/details/2569760.SHtmL<br></p>
<h3>1968年、京剧表演艺术家荀慧生逝世</h3><br>
<p>1972年、美国总统哈·S·杜鲁门逝世<br> | 来源：http://www.m.jhcq.asia/Article/details/6308220.SHtmL<br></p>
<h3>2004年、印度洋海啸发生</h3><br>
<p>2006年、第三十八任总统杰拉尔德·鲁道夫·特逝世<br> | 来源：http://www.m.jhcq.asia/Article/details/5991922.SHtmL<br></p>
<h3>2009年、前中国足球运动员栾义军逝世</h3><br>
<p>【AI大模型接入SDK】LLMManager类架构与智能指针选型<br> | 来源：http://www.m.jhcq.asia/Article/details/4956041.SHtmL<br></p>
<h3>AI 已经开始做原创科研了吗？</h3><br>
<p>把 JupyterLab 搬到鸿蒙 PC：Electron 壳 + 浏览器内 Python 内核的移植实战<br> | 来源：http://www.m.jhcq.asia/Article/details/8343687.SHtmL<br></p>
<h3>AI 视频生成能不能真正跑通？MoneyPrinterTurbo 本地制作、远程访问与授权验证</h3><br>
<p>QQ 机器人怎么接上 AI？用 AstrBot + NapCat 搭一套可扩展的 DeepSeek 助手<br> | 来源：http://www.m.jhcq.asia/Article/details/5007582.SHtmL<br></p>
<h3>把 Jupyter Notebook 搬到鸿蒙 PC：同栈双胞胎的 Notebook-first 移植实战</h3><br>
<p>AI 不只回答问题：用 Hermes Agent 把微信指令接到 Windows 电脑上<br> | 来源：http://www.m.jhcq.asia/Article/details/9899712.SHtmL<br></p>
<h3>【AI智能体】Cursor 规则配置项目实战操作详解</h3><br>
<p>设备都联网了，故障还靠人排查：工业数据库该换个选法了<br> | 来源：http://www.m.jhcq.asia/Article/details/2204856.SHtmL<br></p>
<h3>88%在用，不到10%完成规模化部署——AI Agent落地差在哪里</h3><br>
<p>想把漫画集中到自己的服务器？Teemii 从 Docker 部署到远程阅读实战<br> | 来源：http://www.m.jhcq.asia/Article/details/4722544.SHtmL<br></p>
<h3>LangChain RAG ：文本向量与内存向量存储</h3><br>
<p>【LibreCAD 2D架构】从 addHistory 到 RS_UndoCycle：LibreCAD 里的两套 History 与撤销机制<br> | 来源：http://www.m.jhcq.asia/Article/details/7397291.SHtmL<br></p>
<h3>用纯 Rust 重写 Podcastfy：把网页、PDF 和一段文字，变成一档双人对话播客</h3><br>
<p>让 AI 直接查公司数据库？先给 SQL 加三道闸：基于蓝耘 MaaS 的只读查询助手<br> | 来源：http://www.m.jhcq.asia/Article/details/4641521.SHtmL<br></p>
<h3>整理极空间时我试了件好玩的事：Docker 跑起马里奥，再用 cpolar 带到外网</h3><br>
<p>【黑马点评 | 第一篇】从 Session 到 Redis+Token 的改造与拦截器实现<br> | 来源：http://www.m.jhcq.asia/Article/details/6087872.SHtmL<br></p>
<h3>想让喜欢的角色在微信里陪聊？KouriChat 从本地部署到公网管理完整配置</h3><br>
<p>SonarQube 鸿蒙 PC 适配全记录：从重量服务端到本地扫描与质量结果闭环<br> | 来源：http://www.m.jhcq.asia/Article/details/3464504.SHtmL<br></p>
<h3>Paperless-ngx 部署实战：PostgreSQL + Redis 文档库与固定公网访问</h3><br>
<p>Natapp 内网穿透实战：从注册到远程桌面，一步步把内网服务接到公网<br> | 来源：http://www.m.jhcq.asia/Article/details/7575005.SHtmL<br></p>
<h3>不想把生活都发到社交平台?用Moments在NAS上搭一个自己的记录页</h3><br>
<p>基于天地图 Cesium 三维服务实现三维地球及地球自转实践<br> | 来源：http://www.m.jhcq.asia/Article/details/8867487.SHtmL<br></p>
<h3>想要更轻的 Docker 管理面板？用 Dockhand 管飞牛 NAS 上的容器与 Compose</h3><br>
<p>网络原理（网络层，数据链路层）<br> | 来源：http://www.m.jhcq.asia/Article/details/9432870.SHtmL<br></p>
<h3>Flutter 鸿蒙插件适配实战：用 flutter_device_name 0.0.3 读取用户设备名称</h3><br>
<p>数据织网者：Jsoncpp库深度解析——从C++原生JSON处理到工程级数据交互实战全攻略<br> | 来源：http://www.m.jhcq.asia/Article/details/6430503.SHtmL<br></p>
<h3>搞清 Socket、TCP、MQTT 的通信关系：从底层协议到物联网实战</h3><br>
<p>饮用水报告：72%成年人未达适宜摄入量<br> | 来源：http://www.m.jhcq.asia/Article/details/2603895.SHtmL<br></p>
<h3>推动健康中国建设取得决定性进展</h3><br>
<p>胖东来“不续聘”违法吗？律师解读<br> | 来源：http://www.m.jhcq.asia/Article/details/6444724.SHtmL<br></p>
<h3>父亲撞死人让儿子顶包 全家串供掩盖</h3><br>
<p>中秋前夕月饼市场销量近乎腰斩<br> | 来源：http://www.m.jhcq.asia/Article/details/5226471.SHtmL<br></p>
<h3>女子轻生怕疼放弃后捅刺老人获刑6年</h3><br>
<p>未来5年看病就医将有哪些变化<br> | 来源：http://www.m.jhcq.asia/Article/details/4321864.SHtmL<br></p>
<h3>一天中最该喝水的几个时刻</h3><br>
<p>“停止资助学生后反遭威胁”系造谣<br> | 来源：http://www.m.jhcq.asia/Article/details/8270392.SHtmL<br></p>
<h3>李一桐用8公斤水杯喝水</h3><br>
<p>45岁马苏谈坦然面对落差<br> | 来源：http://www.m.jhcq.asia/Article/details/8482776.SHtmL<br></p>
<h3>怎么看马斯克对中国AI的评价</h3><br>
<p>女孩河边约会后失踪 遗体已找到火化<br> | 来源：http://www.m.jhcq.asia/Article/details/7767575.SHtmL<br></p>
<h3>于东来回应“四年合同制”</h3><br>
<p>油价将在9月24日24时调整<br> | 来源：http://www.m.jhcq.asia/Article/details/3164156.SHtmL<br></p>
<h3>国内最小蛇种钩盲蛇现身广东河源</h3><br>
<p>广州现8米高巨型“哈基米”<br> | 来源：http://www.m.jhcq.asia/Article/details/3302803.SHtmL<br></p>
<h3>卫健委：要引导抵制不正确婚育观</h3><br>
<p>南昌地铁通报3人钻闸机逃票<br> | 来源：http://www.m.jhcq.asia/Article/details/4955992.SHtmL<br></p>
<h3>宇树被一群打工机器人包围了</h3><br>
<p>英国三地为何突然闹“脱英”<br> | 来源：http://www.m.jhcq.asia/Article/details/3148961.SHtmL<br></p>
<h3>浙大开学典礼一教授因发型走红</h3><br>
<p>游客建议“泸州东站”改名 官方回应<br> | 来源：http://www.m.jhcq.asia/Article/details/2534702.SHtmL<br></p>
<h3>魏德尔要求停止援乌并要高额赔偿</h3><br>
<p>陈小春演唱会退场站箱子里被推着走<br> | 来源：http://www.m.jhcq.asia/Article/details/1040773.SHtmL<br></p>
<h3>外交部回应马斯克等涉中国AI言论</h3><br>
<p>高考失参军入伍 他用12年读完博士<br> | 来源：http://www.m.jhcq.asia/Article/details/7031047.SHtmL<br></p>
<h3>女子趁算命老人睡着偷走现金</h3><br>
<p>莫迪：印发展对华关系不受第三方影响<br> | 来源：http://www.m.jhcq.asia/Article/details/5373462.SHtmL<br></p>
<h3>男子10块钱衣服穿20年却自费30万支教</h3><br>
<p>民谣歌手赵雷鸟巢开演唱会意味着什么<br> | 来源：http://www.m.jhcq.asia/Article/details/1230985.SHtmL<br></p>
<h3>韩方：名古屋亚运会住宿条件史上最差</h3><br>
<p>哪吒汽车要被“太乙圣莲”复活了吗<br> | 来源：http://www.m.jhcq.asia/Article/details/8854293.SHtmL<br></p>
<h3>女厅官被双开：对家人失管失教</h3><br>
<p>AI的“原子弹时刻”来了吗<br> | 来源：http://www.m.jhcq.asia/Article/details/7932814.SHtmL<br></p>
<h3>老人手机不停弹广告关不掉 小伙帮忙</h3><br>
<p>国防部：助长日本军事野心将祸及自身<br> | 来源：http://www.m.jhcq.asia/Article/details/7685659.SHtmL<br></p>
<h3>俄军新坦克出厂自带钢笼网罩</h3><br>
<p>脑出血：被低估的健康杀手<br> | 来源：http://www.m.jhcq.asia/Article/details/4190275.SHtmL<br></p>
<h3>亚运会男篮八强对阵出炉</h3><br>
<p>《交锋》背后被忽略的台海暗战<br> | 来源：http://www.m.jhcq.asia/Article/details/6241697.SHtmL<br></p>
<h3>日媒：高市政权被指介入冲绳选举</h3><br>
<p>中端手机怎么越来越少了<br> | 来源：http://www.m.jhcq.asia/Article/details/5471745.SHtmL<br></p>
<h3>原油价格大涨背后发生了什么</h3><br>
<p>封总，太太想跟你离婚很久了<br> | 来源：http://www.m.jhcq.asia/Article/details/2879196.SHtmL<br></p>
<h3>全家偷听我心声杀疯了,我负责吃奶</h3><br>
<p>我只想安静地打游戏<br> | 来源：http://www.m.jhcq.asia/Article/details/8320512.SHtmL<br></p>
<h3>制皮百年，我成了魔门巨头</h3><br>
<p>HarmonyOS 互动卡片实战：破框动效、系统裁决与省电模式的坑<br> | 来源：http://www.m.jhcq.asia/Article/details/6246026.SHtmL<br></p>
<h3>HarmonyOS 7 画中画实战：让视频住进小窗</h3><br>
<p>都 2026 年了还在用 LIMIT 深分页？聊聊它为什么慢，以及为什么没人敢删<br> | 来源：http://www.m.jhcq.asia/Article/details/4744317.SHtmL<br></p>
<h3>刚刚，阿迪王呼吁为AI紧急降速，马斯克奥特曼罕见完全支持：递归自我进化太危险了</h3><br>
<p>Astra写的代码，人类已经看不懂了<br> | 来源：http://www.m.jhcq.asia/Article/details/6759165.SHtmL<br></p>
<h3>左手推理成本暴降96%，右手性能反超大模型！当小模型学会了何时求助</h3><br>
<p>算法工程师要失业了？阿里和浙大联手提出Astar，用AI指导AI系统进化<br> | 来源：http://www.m.jhcq.asia/Article/details/5759605.SHtmL<br></p>
<h3>AI能解千禧难题，也能杀死人类？华尔街日报拉响末日警报</h3><br>
<p>MyBatis 启动的时候都在干什么：从 MappedStatement 说起<br> | 来源：http://www.m.jhcq.asia/Article/details/4430101.SHtmL<br></p>
<h3>全网震撼！菲奖得主未解难题，竟被两名高中生用AI攻破了</h3><br>
<p>GPT-6 Astra开放Plus！20美元只能拿它干活，不能聊天<br> | 来源：http://www.m.jhcq.asia/Article/details/1367752.SHtmL<br></p>
<h3>GPT-6 Astra一年狂赚1.5万美元！三倍碾压Claude</h3><br>
<p>AI真的跑太快？刚刚，Dario最新长文喊话AI限速，OpenAI今年也不IPO了<br> | 来源：http://www.m.jhcq.asia/Article/details/6991851.SHtmL<br></p>
<h3>AI自动写综述做到什么程度了？浙大、上交提出DAS，一小时生成面向发表的Academic Survey</h3><br>
<p>太美了！这个中国传统色网站绝了！<br> | 来源：http://www.m.jhcq.asia/Article/details/6677099.SHtmL<br></p>
<h3>Claude Code - 环境变量与开发配置：把 Claude Code 调成你想要的样子</h3><br>
<p>OpenAI智能体还攻击过Ruby生态？但选择当鸵鸟！<br> | 来源：http://www.m.jhcq.asia/Article/details/9513959.SHtmL<br></p>
<h3>中国物理AI大突破：PhysBrain 1.5登顶全球开源榜一，空间智能与GPT-6 Astra并驾齐驱</h3><br>
<p>Go1.27 新特性：Goroutine 泄露分析的新突破！<br> | 来源：http://www.m.jhcq.asia/Article/details/2435059.SHtmL<br></p>
<h3>谷歌Meta被锤刷榜！Gemini暴跌70分，Top 两秒变倒数第三</h3><br>
<p>Looped Flows：不做完整BPTT，也能让早期循环状态为后续推理铺路<br> | 来源：http://www.m.jhcq.asia/Article/details/7032725.SHtmL<br></p>
<h3>个性化智能体强化学习框架上线，8B模型盲测第一</h3><br>
<p>OpenAI年内不上市了！奥特曼支持对手Dario呼吁：AI该踩刹车了<br> | 来源：http://www.m.jhcq.asia/Article/details/0493617.SHtmL<br></p>
<h3>TMC'26 | 清华发布物理引导的扩散模型，无线信道多尺度预测提升37.19%</h3><br>
<p>配套CLI与Skills，浙大开源可插拔Agent评测底座<br> | 来源：http://www.m.jhcq.asia/Article/details/8945076.SHtmL<br></p>
<h3>探索RSI，生数新世界模型让机器人开始自我进化</h3><br>
<p>官宣！OpenAI关停史上最快模型<br> | 来源：http://www.m.jhcq.asia/Article/details/0772076.SHtmL<br></p>
<h3>Palantir Ontology 本体论深度拆解：企业 Agent 的"世界模型"，为什么只要五个构建块？</h3><br>
<p>老黄气炸，手撕A\！27岁研究员：AI要杀光所有人<br> | 来源：http://www.m.jhcq.asia/Article/details/0257804.SHtmL<br></p>
<h3>独家：黄仁勋或砸100亿投注Anthropic巨额IPO！</h3><br>
<p>震撼！果蝇大脑成功接上了ChatGPT<br> | 来源：http://www.m.jhcq.asia/Article/details/8897768.SHtmL<br></p>
<h3>面试真题：华为与华三防火墙安全策略配置比对</h3><br>
<p>Rust 下一代 Trait Solver 正式登场，开发者会受到哪些影响？<br> | 来源：http://www.m.jhcq.asia/Article/details/8183431.SHtmL<br></p>
<h3>Claude Code负责人：AI写的生产代码标准该更高，靠每日fuzzer和自动审查守住门槛</h3><br>
<p>MindTopo测14个多模态模型：所有模型的交互规划都弱于静态推理<br> | 来源：http://www.m.jhcq.asia/Article/details/4407481.SHtmL<br></p>
<h3>刚刚，Dario紧急抛出AI全球共管计划！</h3><br>
<p>智谱提前剧透GLM-6.0：完全自训练方法公开了<br> | 来源：http://www.m.jhcq.asia/Article/details/4674454.SHtmL<br></p>
<h3>AI Harness 上下文工程：你可能只看到了冰山一角</h3><br>
<p>面试官：讲一讲多 Agent 协作如何保持一致性<br> | 来源：http://www.m.jhcq.asia/Article/details/4522706.SHtmL<br></p>
<h3>为什么基础RAG在多跳推理中表现不佳（以及GraphRAG如何解决它）</h3><br>
<p>OpenAI 发布官方指南：GPT-6 Astra 来了，你写的那些 Skill 都该扔了<br> | 来源：http://www.m.jhcq.asia/Article/details/0077966.SHtmL<br></p>
<h3>为什么背熟了 JS 八股文，一碰到场景题还是答偏？</h3><br>
<p>RAG企业知识库实战：Spring AI + pgvector，答对率从42%干到78%<br> | 来源：http://www.m.jhcq.asia/Article/details/0558751.SHtmL<br></p>
<h3>普林斯顿RLT：超级智能的黎明！Transformer无限推理深度</h3><br>
<p>字节开源了一个神级 Agent 项目：36.6K Star，Token 直降 91%<br> | 来源：http://www.m.jhcq.asia/Article/details/2380990.SHtmL<br></p>
<h3>三面Agnet被问："你说Prompt系统分四层—那组装时为啥要最稳定的放最前面？"我挠了挠头，才知道到自己只是照着文档写的，原理没搞懂。</h3><br>
<p>第 14 篇：端口：进程的“门牌号”<br> | 来源：http://www.m.jhcq.asia/Article/details/5076287.SHtmL<br></p>
<h3>Spring Boot 启动冲刺：耗时剖析、懒加载策略与事件驱动初始化优化</h3><br>
<p>摧毁伊朗核计划，世界上最厉害的网络病毒，被AI解密后开源了！<br> | 来源：http://www.m.jhcq.asia/Article/details/9295070.SHtmL<br></p>
<h3>OCR识图添加转表格功能 PaddleOCR-V6-Portable -1.01</h3><br>
<p>PDF盖章和盖骑缝章工具1.1<br> | 来源：http://www.m.jhcq.asia/Article/details/5583166.SHtmL<br></p>
<h3>【原创游戏】像素火线：末日突围 v0.1 — 单文件绿色版 ·支持 4 人局域网联机</h3><br>
<p>数据光盘刻录工具 v1.0.0：支持 CD/DVD 多次追加、读取已有内容和刻录校验<br> | 来源：http://www.m.jhcq.asia/Article/details/3824480.SHtmL<br></p>
<h3>软件安装包管理系统 v1.0（已更新2.0版本）</h3><br>
<p>震撼发布：ZXC自动浏览器V0.1版本（市面上没有任何相关竞品，适配vue等所有框架）<br> | 来源：http://www.m.jhcq.asia/Article/details/9544409.SHtmL<br></p>
<h3>TranslucentTB（任务栏透明工具）v2026.2 绿色便携版</h3><br>
<p>截图工具 PixPin 3.5.5.1 便携正式版<br> | 来源：http://www.m.jhcq.asia/Article/details/6378476.SHtmL<br></p>
<h3>电子书格式互转软件包括（epub转PDF、MOBI转PDF、AZW3转pdf）</h3><br>
<p>股票及加密货币历史价格下载工具<br> | 来源：http://www.m.jhcq.asia/Article/details/9509071.SHtmL<br></p>
<h3>NetBlocker - 进程断网工具（路由黑洞+防火墙拦截）</h3><br>
<p>查看硬盘健康度软件gsmartcontrol-2.0.2-win64最新版个人汉化<br> | 来源：http://www.m.jhcq.asia/Article/details/8275064.SHtmL<br></p>
<h3>完美解码PureCodec20260826官方版&绿色版</h3><br>
<p>WorkBuddy多账号切换v15【保留工作区】<br> | 来源：http://www.m.jhcq.asia/Article/details/8938940.SHtmL<br></p>
<h3>UFS改U盘主控，对应支持型号及量产工具</h3><br>
<p>短视频无水印解析下载 v1.0.0<br> | 来源：http://www.m.jhcq.asia/Article/details/2864045.SHtmL<br></p>
<h3>小学、初中、高中电子课本下载工具 tchMaterial-parser v4.2</h3><br>
<p>手机转电脑麦克风工具 MicYou 2.0.3<br> | 来源：http://www.m.jhcq.asia/Article/details/6942848.SHtmL<br></p>
<h3>最强逆向大模型GLM-5.3无道德无限制驱动Frida Stalker绕过银行某梆检测</h3><br>
<p>网络监控拓扑图设计工具V1.0.0<br> | 来源：http://www.m.jhcq.asia/Article/details/1717884.SHtmL<br></p>
<h3>个性化字帖生成工具V1.4.1</h3><br>
<p>视频自动分段工具v1（更新V2）<br> | 来源：http://www.m.jhcq.asia/Article/details/6382747.SHtmL<br></p>
<h3>化学虚拟实验室Unreal_Chemist_v3.0.3_zh_RC2中文版(部分汉化)</h3><br>
<p>配置拉满价格夯爆大众安徽与众08猎影版暨全系正式上市<br> | 来源：http://www.m.jhcq.asia/Article/details/7374690.SHtmL<br></p>
<h3>小鹏机器人生产线正式启用，全球首位高阶通用人形机器人完成自动化总装并自主走下产线</h3><br>
<p>多项重磅新品亮相9月7日华为全场景新品发布会<br> | 来源：http://www.m.jhcq.asia/Article/details/4235851.SHtmL<br></p>
<h3>全新阔直板，先锋阔体验HUAWEI Pura X View正式发布</h3><br>
<p>非凡在握，从容左右 HUAWEI Mate XT 2 非凡大师全新发布<br> | 来源：http://www.m.jhcq.asia/Article/details/0346226.SHtmL<br></p>
<h3>舒适降噪全新升级！华为FreeBuds 7 悦彰耳机打造半入耳新选择</h3><br>
<p>华为WATCH 6系列售价2799元起，重新定义2026年旗舰智能手表实力！<br> | 来源：http://www.m.jhcq.asia/Article/details/1852973.SHtmL<br></p>
<h3>42.99万起！PHEV/EV双动力齐发，岚图梦想家9开启全国预订通道</h3><br>
<p>起步即搭载L3架构，阔五座开创者启境GX7正式预售24.99-31.19万<br> | 来源：http://www.m.jhcq.asia/Article/details/4194913.SHtmL<br></p>
<h3>FREELANDER神行者8 大六座版正式上市，限时权益价29.99万元起</h3><br>
<p>大疆Osmo Pocket 4P携手摄影指导泷本干也推出短片《寻她不遇》<br> | 来源：http://www.m.jhcq.asia/Article/details/1931590.SHtmL<br></p>
<h3>品牌归一，承诺不变：安克开启新篇章</h3><br>
<p>Sonos系统迎来多款重磅新品，重塑家庭、商用音频体验<br> | 来源：http://www.m.jhcq.asia/Article/details/9473156.SHtmL<br></p>
<h3>全场景智享硬核SUV 传祺越7开启预售 权益价17.18万-21.78万</h3><br>
<p>上市即王炸！比亚迪海狮08正式上市 22.99万元起，重新定义科技旗舰SUV<br> | 来源：http://www.m.jhcq.asia/Article/details/8887548.SHtmL<br></p>
<h3>Sonos发布全新一代操作系统Sonos 27</h3><br>
<p>巨简单，更懂家！海信JUOS正式发布：行业首个家庭智能伴侣级AIOS<br> | 来源：http://www.m.jhcq.asia/Article/details/6129850.SHtmL<br></p>
<h3>比亚迪第10000座闪充站落成，闪充中国达成关键里程碑</h3><br>
<p>年轻人的超拉风小钢炮，长城欧拉5GT和运动款成都车展上市，限时换新价7.18万元<br> | 来源：http://www.m.jhcq.asia/Article/details/6579930.SHtmL<br></p>
<h3>小鹏第二代VLA大模型迎来首次重大升级，AI开始理解“时间”</h3><br>
<p>抢先置换价9.49万元起，全球品质纯电SUV风云T7正式上市！<br> | 来源：http://www.m.jhcq.asia/Article/details/0048624.SHtmL<br></p>
<h3>焕新价24.98万起，北京越野泰钽700正式上市！</h3><br>
<p>“和佳能一路向海”再启程 2026第四届佳能海洋摄影季在深圳启幕<br> | 来源：http://www.m.jhcq.asia/Article/details/6240294.SHtmL<br></p>
<h3>9天3万公里淬炼量产实力，仰望U7驾驶者大会解锁豪华驾控新可能</h3><br>
<p>打印即快乐，“佳能小G灵快乐市集”登陆沈阳，持续提升K12家庭幸感<br> | 来源：http://www.m.jhcq.asia/Article/details/0169950.SHtmL<br></p>
<h3>大五座王者来了！比亚迪第三代唐成都车展亮相，预计四季度上市</h3><br>
<p>49 年底盘专家再出发：CUSCO 2026 焕新计划正式发布<br> | 来源：http://www.m.jhcq.asia/Article/details/7653945.SHtmL<br></p>
<h3>多维协同赋能影像新境：DJI 大疆专业影像生态亮相 BIRTV 2026</h3><br>
<p>享界全系四车型亮相成都车展，享界G9如何用科技重写硬派SUV规则？<br> | 来源：http://www.m.jhcq.asia/Article/details/0554419.SHtmL<br></p>
<h3>鼎力人生十全十美！长城H10硬核实力解锁全家美好出行</h3><br>
<p>专访爆火「机器鸭」背后的硬件推手：这是个信号，未来推动新故事的并非硬件<br> | 来源：http://www.m.jhcq.asia/Article/details/9586199.SHtmL<br></p>
<h3>苹果的折叠屏等了十五年，体验还差临门一脚</h3><br>
<p>OpenAI、Anthropic 再次发出「AI 末日」警告；小米澎程今日全国交付；Deepseek 灰度测试 AI 语音对话<br> | 来源：http://www.m.jhcq.asia/Article/details/8869905.SHtmL<br></p>
<h3>AI 时代的「4399」，可把我玩嗨了｜AI 上新</h3><br>
<p>DeepSeek V4.1 Flash 发布；罗永浩狂喷苹果折叠屏：全是抄的；马斯克「无聊公司」融资 30 亿美元｜极客早知道<br> | 来源：http://www.m.jhcq.asia/Article/details/1913008.SHtmL<br></p>
<h3>走出聊天框，Agent 开始进入现实世界</h3><br>
<p>微信，悄悄迈出 AI 社交的第一步<br> | 来源：http://www.m.jhcq.asia/Article/details/1725171.SHtmL<br></p>
<h3>对话极壳创始人孙宽：年出货 3 万台后，外骨骼「全班第一」的成长和焦虑</h3><br>
<p>苹果进入特努斯时代，首发 15999 元折叠屏 iPhone；Deepseek 被曝备战科创板 IPO；谷歌埃森哲组建千人 FDE 团队 | 极客早知道<br> | 来源：http://www.m.jhcq.asia/Article/details/7306655.SHtmL<br></p>
<h3>苹果第一台折叠 iPhone，15999 元起</h3><br>
<p>千问办公发布多人工作台，重写企业软件的最后一公里<br> | 来源：http://www.m.jhcq.asia/Article/details/7456675.SHtmL<br></p>
<h3>折叠屏 iPhone 初期产量受限，每日仅数百部；环比增长 379%，腾讯 HY4 登顶全球大模型调用榜；特斯拉时隔 19 个月再降价｜极客早知道</h3><br>
<p>IFA 2026 现场：下一代穿戴设备的本质，是把录音笔和摄像头戴在身上<br> | 来源：http://www.m.jhcq.asia/Article/details/6779114.SHtmL<br></p>
<h3>单人一月烧掉 19 万，硅谷开始倒查员工 AI 账单</h3><br>
<p>传字节开发实时空间视频生成模型；微信内测「AI 社交」功能；华为小米同天发布折叠屏手机<br> | 来源：http://www.m.jhcq.asia/Article/details/1300497.SHtmL<br></p>
<h3>AI 时代，「种草」这件事会变成什么样？</h3><br>
<p>判断用不用你的软件，Agent 只需 500 个 Token<br> | 来源：http://www.m.jhcq.asia/Article/details/8631720.SHtmL<br></p>
<h3>童欣加入 Meshy，3D 世界终于等到自己的「互联网时刻」</h3><br>
<p>「AI Native 」不是魔法，「创业者」这三个字依旧厚重<br> | 来源：http://www.m.jhcq.asia/Article/details/3490457.SHtmL<br></p>
<h3>麒麟 9050 Pro 现身、余承东秀英文，华为新三折叠太有活了</h3><br>
<p>被误解多年的“国民油”，成分不输橄榄油，炒菜健康又实惠！<br> | 来源：http://www.m.jhcq.asia/Article/details/5164862.SHtmL<br></p>
<h3>苹果更新App Store审核指南；Microsoft 365 Copilot引入xAI Grok模型；25位菲尔兹奖得主联合发表声明</h3><br>
<p>以为在锻炼其实在玩命：居家健身“翻车”图鉴<br> | 来源：http://www.m.jhcq.asia/Article/details/3089777.SHtmL<br></p>
<h3>卖补剂却劝人“少吃点”？这家公司反其道而行硬刚3600亿保健市场</h3><br>
<p>脑内强制播放Bad apple，被困无尽游戏地狱，赛博果蝇也会流下电子眼泪吗？<br> | 来源：http://www.m.jhcq.asia/Article/details/8617283.SHtmL<br></p>
<h3>有兄弟姐妹，成了中国相亲鄙视链的最底端</h3><br>
<p>“HYROX比赛就是专门针对你的死亡陷阱，你还傻乎乎地跳进来了”<br> | 来源：http://www.m.jhcq.asia/Article/details/3802981.SHtmL<br></p>
<h3>开海后的第一口鲜，必须是大连！</h3><br>
<p>马上都2027年了，你要还拿旧拖把跟生活死磕，那我真替你腰疼！！！<br> | 来源：http://www.m.jhcq.asia/Article/details/3752924.SHtmL<br></p>
<h3>5 人聚餐后全部确诊，4 人肝受损！劝你一口别吃</h3><br>
<p>"午夜慌张""事后解药"：女性用品名已经疯了<br> | 来源：http://www.m.jhcq.asia/Article/details/0920217.SHtmL<br></p>
<h3>把狗拍成网红，月入1万5，我成了家里的“啃狗族”</h3><br>
<p>美国太空司令部完成首次实飞太空演习；OpenAI因Astra需求暂停部分新订阅；宇树科技开源60亿参数具身基座模型<br> | 来源：http://www.m.jhcq.asia/Article/details/2712057.SHtmL<br></p>
<h3>一泡古人的屎，凭什么成了无价之宝？</h3><br>
<p>164:1，整个地球，只有美国反对<br> | 来源：http://www.m.jhcq.asia/Article/details/2588947.SHtmL<br></p>
<h3>邓紫棋小说《启示路》入围银河奖，我们帮你把书看完了</h3><br>
<p>苹果发布iPhone 18 Pro系列及首款折叠屏iPhone Duo；中国西南首次发现丹尼索瓦人化石；日本暴发梅毒疫情<br> | 来源：http://www.m.jhcq.asia/Article/details/4513590.SHtmL<br></p>
<h3>AI狂飙的时代，蚂蚁森林要再种一棵“异想天开”的树</h3><br>
<p>一个27岁的AI研究员从Anthropic辞职了，因为他担心AI会导致人类灭绝。<br> | 来源：http://www.m.jhcq.asia/Article/details/3323391.SHtmL<br></p>
<h3>阳台出现大白肉虫不要丢，放在土里养一养，丈夫都馋哭了</h3><br>
<p>新任 CEO 首秀，苹果折叠屏最贵卖两万六<br> | 来源：http://www.m.jhcq.asia/Article/details/8863888.SHtmL<br></p>
<h3>OpenAI智能体一周末攻克千禧难题，纽约大学教授质问：你是不是看过我的草稿？</h3><br>
<p>AI攻克纳维-斯托克斯千禧年难题；Meta发布个人AI智能体Muse；Cybercab乘客端意外出现虚拟控制杆<br> | 来源：http://www.m.jhcq.asia/Article/details/4204730.SHtmL<br></p>
<h3>反差出圈！国产“青春舱”内地卖不动，港岛爆单？消费真相太现实</h3><br>
<p>游客在山里撒了泡尿，为什么最后要出动直升机搬走325只雪羊？<br> | 来源：http://www.m.jhcq.asia/Article/details/5284330.SHtmL<br></p>
<h3>“崩老头”屹立在 AI 风口之上</h3><br>
<p>不是消费降级吗？国民神车五菱宏光MINI，怎么没人买了呢？<br> | 来源：http://www.m.jhcq.asia/Article/details/7274893.SHtmL<br></p>
<h3>OpenAI智能体劫持德国网站发布万余条信息；小米多款新品重磅亮相；最高人民法院首次发布AI司法裁判规则</h3><br>
<p>狂开45家 咨询量翻3倍！这家社区版长寿小店，击中了谁的痛点？<br> | 来源：http://www.m.jhcq.asia/Article/details/7246523.SHtmL<br></p>
<h3>超过30%的女性月经过多，有人脑子发“雾”就因为它</h3><br>
<p>《动物迷惑行为大赏324》<br> | 来源：http://www.m.jhcq.asia/Article/details/8145365.SHtmL<br></p>
<h3>师兄快走！这里就交给我们姐妹吧！</h3><br>
<p>别脱，要的就是蜘蛛侠！★手机竖屏2003★<br> | 来源：http://www.m.jhcq.asia/Article/details/0575187.SHtmL<br></p>
<h3>误入女儿国！！！欢乐八点档-1772</h3><br>
<p>网络上常见的热门短视频集锦 第三千四百二十八期<br> | 来源：http://www.m.jhcq.asia/Article/details/2297182.SHtmL<br></p>
<h3>兄弟我求你个事儿【今天有什么好笑的 #2506】</h3><br>
<p>网络上常见的热门短视频集锦 第三千四百二十七期<br> | 来源：http://www.m.jhcq.asia/Article/details/4829974.SHtmL<br></p>
<h3>厨师长分享传统川菜“姜汁热味鸡”，伯爷惊叹听都没听说过</h3><br>
<p>【Dina小崽】教师节的一周免费~<br> | 来源：http://www.m.jhcq.asia/Article/details/5228835.SHtmL<br></p>
<h3>令人窒息的韩服王者局节奏！快速看完一局韩服王者斗殴局#828 十三day, ShiauC</h3><br>
<p>无法转让、禁止继承！你的几百个网络账号，没有一个属于你<br> | 来源：http://www.m.jhcq.asia/Article/details/9617540.SHtmL<br></p>
https://plnkr.co/edit/b0fab3f5d7c75af18bff8a8797a837eb</br>https://plnkr.co/plunk/b0fab3f5d7c75af18bff8a8797a837eb</br>https://plnkr.co/edit/73efde9bc07944202b66491dd052807a</br>https://plnkr.co/plunk/73efde9bc07944202b66491dd052807a</br>https://plnkr.co/edit/e18c0fde3b4c366c93af37f71ac068d6</br>https://plnkr.co/plunk/e18c0fde3b4c366c93af37f71ac068d6</br>https://plnkr.co/edit/78fc0cb0a84e56d21623eb02db781bb8</br>https://plnkr.co/plunk/78fc0cb0a84e56d21623eb02db781bb8</br>https://plnkr.co/edit/56c2782fd2f7090553940c6e5adec768</br>https://plnkr.co/plunk/56c2782fd2f7090553940c6e5adec768</br>https://plnkr.co/edit/1ea53b67d47192aa48e0310af045bd66</br>https://plnkr.co/plunk/1ea53b67d47192aa48e0310af045bd66</br>https://plnkr.co/edit/e8a1253218009b198d32d6a86e868f01</br>https://plnkr.co/plunk/e8a1253218009b198d32d6a86e868f01</br>https://plnkr.co/edit/d277d524ecff5061ae84fd2926670ba9</br>https://plnkr.co/plunk/d277d524ecff5061ae84fd2926670ba9</br>https://plnkr.co/edit/f4406f7e4ff64a0c50fc34fdf475fceb</br>https://plnkr.co/plunk/f4406f7e4ff64a0c50fc34fdf475fceb</br>https://plnkr.co/edit/7fbbc2bc432293ac44bdb89bb876507f</br>https://plnkr.co/plunk/7fbbc2bc432293ac44bdb89bb876507f</br>https://plnkr.co/edit/e2ba9040ccdc69ebef30ac3563a5a748</br>https://plnkr.co/plunk/e2ba9040ccdc69ebef30ac3563a5a748</br>https://plnkr.co/edit/6f2c48331ab484b2ff78114298911349</br>https://plnkr.co/plunk/6f2c48331ab484b2ff78114298911349</br>https://plnkr.co/edit/6f1aa1a979bcb7964c17cded5811ca12</br>https://plnkr.co/plunk/6f1aa1a979bcb7964c17cded5811ca12</br>https://plnkr.co/edit/9b8fc050e242f7ff0e2c971e50f5b0c4</br>https://plnkr.co/plunk/9b8fc050e242f7ff0e2c971e50f5b0c4</br>https://plnkr.co/edit/24dc4cd60bb6d1d67e4bb9757de2a0ab</br>https://plnkr.co/plunk/24dc4cd60bb6d1d67e4bb9757de2a0ab</br>https://plnkr.co/edit/f31c6c3fba6bdbb5f65d3ecbed184c81</br>https://plnkr.co/plunk/f31c6c3fba6bdbb5f65d3ecbed184c81</br>https://plnkr.co/edit/c74bc6adb0002c31ee92b49df6ea8b9e</br>https://plnkr.co/plunk/c74bc6adb0002c31ee92b49df6ea8b9e</br>https://plnkr.co/edit/74aaddf755e858ccd6771be609bcb189</br>https://plnkr.co/plunk/74aaddf755e858ccd6771be609bcb189</br>https://plnkr.co/edit/1d515776d58ee5cdedc5994dcbbc915a</br>https://plnkr.co/plunk/1d515776d58ee5cdedc5994dcbbc915a</br>https://plnkr.co/edit/ad1dcbadf75bc5324c8c6a45a894f024</br>https://plnkr.co/plunk/ad1dcbadf75bc5324c8c6a45a894f024</br>https://plnkr.co/edit/7522d0d8da1536a77f0f8c6ca4f1b5b2</br>https://plnkr.co/plunk/7522d0d8da1536a77f0f8c6ca4f1b5b2</br>https://plnkr.co/edit/d397b99fda09e467d632b42bd4da1d1e</br>https://plnkr.co/plunk/d397b99fda09e467d632b42bd4da1d1e</br>https://plnkr.co/edit/d69a3067620d0e55dc291d4577d06758</br>https://plnkr.co/plunk/d69a3067620d0e55dc291d4577d06758</br>https://plnkr.co/edit/9e8c5f2ecc8b828f3a02449208b38a88</br>https://plnkr.co/plunk/9e8c5f2ecc8b828f3a02449208b38a88</br>https://plnkr.co/edit/c6284e7b80483fdd4c0598fad781d2f2</br>https://plnkr.co/plunk/c6284e7b80483fdd4c0598fad781d2f2</br>https://plnkr.co/edit/8ce385b98c9e7b0fde3a78198b584afa</br>https://plnkr.co/plunk/8ce385b98c9e7b0fde3a78198b584afa</br>https://plnkr.co/edit/289bbebee82beb60d79e2530654f0be2</br>https://plnkr.co/plunk/289bbebee82beb60d79e2530654f0be2</br>https://plnkr.co/edit/729b7b506d1154ed2fdbd50c9b19dc5b</br>https://plnkr.co/plunk/729b7b506d1154ed2fdbd50c9b19dc5b</br>https://plnkr.co/edit/b40cdd15f2df56796a89bd802e5160a2</br>https://plnkr.co/plunk/b40cdd15f2df56796a89bd802e5160a2</br>https://plnkr.co/edit/73c84ca43376038db1b178daa849ccac</br>https://plnkr.co/plunk/73c84ca43376038db1b178daa849ccac</br>https://plnkr.co/edit/87b4ac61e69bb1a5b94c31edc69bead4</br>https://plnkr.co/plunk/87b4ac61e69bb1a5b94c31edc69bead4</br>https://plnkr.co/edit/343ccfc8e09a724fb51998db9937a4a6</br>https://plnkr.co/plunk/343ccfc8e09a724fb51998db9937a4a6</br>https://plnkr.co/edit/63d012a3717e239b3921ec402ecc9bb9</br>https://plnkr.co/plunk/63d012a3717e239b3921ec402ecc9bb9</br>https://plnkr.co/edit/7fb74d18e546928bf6f5c4115d2db644</br>https://plnkr.co/plunk/7fb74d18e546928bf6f5c4115d2db644</br>https://plnkr.co/edit/9b2a10a6fd350d01c018cc2d3c6d1bf2</br>https://plnkr.co/plunk/9b2a10a6fd350d01c018cc2d3c6d1bf2</br>https://plnkr.co/edit/9e1f79e284168a269ee1c63b65176808</br>https://plnkr.co/plunk/9e1f79e284168a269ee1c63b65176808</br>https://plnkr.co/edit/d72a24b86b6a3efb044d62afaae6278f</br>https://plnkr.co/plunk/d72a24b86b6a3efb044d62afaae6278f</br>https://plnkr.co/edit/6f79bfa100e4c97fb5ac03654e562e7a</br>https://plnkr.co/plunk/6f79bfa100e4c97fb5ac03654e562e7a</br>https://plnkr.co/edit/5fcab77eb0cf029d0bd85530853bbbfc</br>https://plnkr.co/plunk/5fcab77eb0cf029d0bd85530853bbbfc</br>https://plnkr.co/edit/d356e9ecbc578cb433acf7b97c988717</br>https://plnkr.co/plunk/d356e9ecbc578cb433acf7b97c988717</br>https://plnkr.co/edit/8bac5e30244598f330d8045d427e0d0c</br>https://plnkr.co/plunk/8bac5e30244598f330d8045d427e0d0c</br>https://plnkr.co/edit/dc4557010ca2e94a4bfa8d8433a6204b</br>https://plnkr.co/plunk/dc4557010ca2e94a4bfa8d8433a6204b</br>https://plnkr.co/edit/8e4302d26fec8e54697fa4317ac350ae</br>https://plnkr.co/plunk/8e4302d26fec8e54697fa4317ac350ae</br>https://plnkr.co/edit/c05328109defde01c652ee38aca618a6</br>https://plnkr.co/plunk/c05328109defde01c652ee38aca618a6</br>https://plnkr.co/edit/79820e188822247b7a96a2addaaf5768</br>https://plnkr.co/plunk/79820e188822247b7a96a2addaaf5768</br>https://plnkr.co/edit/044ac6b8827e33f5126d68eb9df3857d</br>https://plnkr.co/plunk/044ac6b8827e33f5126d68eb9df3857d</br>https://plnkr.co/edit/7fccbc3cafd93318b19978c9996fea9d</br>https://plnkr.co/plunk/7fccbc3cafd93318b19978c9996fea9d</br>https://plnkr.co/edit/531a7b57441c05f1e0d28c5be5504111</br>https://plnkr.co/plunk/531a7b57441c05f1e0d28c5be5504111</br>https://plnkr.co/edit/64dbcc69e7dd093f5a7b591108521444</br>https://plnkr.co/plunk/64dbcc69e7dd093f5a7b591108521444</br>https://plnkr.co/edit/875385fcb6cb07d70f7faa3945edf86c</br>https://plnkr.co/plunk/875385fcb6cb07d70f7faa3945edf86c</br>https://plnkr.co/edit/2e9c515b2275fc611d50b51010866211</br>https://plnkr.co/plunk/2e9c515b2275fc611d50b51010866211</br>https://plnkr.co/edit/94908e0bee4661151f1c0171fd921b7a</br>https://plnkr.co/plunk/94908e0bee4661151f1c0171fd921b7a</br>https://plnkr.co/edit/bbc7817287a49052a3fb3a1fdf989675</br>https://plnkr.co/plunk/bbc7817287a49052a3fb3a1fdf989675</br>https://plnkr.co/edit/75afa2cc113cd722049943508926d504</br>https://plnkr.co/plunk/75afa2cc113cd722049943508926d504</br>https://plnkr.co/edit/e0a8f54994de68bcd756b752d13d5c59</br>https://plnkr.co/plunk/e0a8f54994de68bcd756b752d13d5c59</br>https://plnkr.co/edit/7f3e22aaeb095ef85ba1258fb3ab87d2</br>https://plnkr.co/plunk/7f3e22aaeb095ef85ba1258fb3ab87d2</br>https://plnkr.co/edit/c9ef3b001322b568b34da3c227baec3b</br>https://plnkr.co/plunk/c9ef3b001322b568b34da3c227baec3b</br>https://plnkr.co/edit/4849ae1fd78bac3fa1390c96a79a5ca0</br>https://plnkr.co/plunk/4849ae1fd78bac3fa1390c96a79a5ca0</br>https://plnkr.co/edit/fb26ff441651dd0254b6a15e8e259393</br>https://plnkr.co/plunk/fb26ff441651dd0254b6a15e8e259393</br>https://plnkr.co/edit/3ce30f8633be2083a668081fdf1a8ca8</br>https://plnkr.co/plunk/3ce30f8633be2083a668081fdf1a8ca8</br>https://plnkr.co/edit/c4ef2e8e2dd85d33f0e1192dae3c76ec</br>https://plnkr.co/plunk/c4ef2e8e2dd85d33f0e1192dae3c76ec</br>https://plnkr.co/edit/5dd7be3a8bfa66a2cc181b0f41e06d06</br>https://plnkr.co/plunk/5dd7be3a8bfa66a2cc181b0f41e06d06</br>https://plnkr.co/edit/bd91a043a0deccce33942b408b6354f2</br>https://plnkr.co/plunk/bd91a043a0deccce33942b408b6354f2</br>https://plnkr.co/edit/2e7c98255ed8b02a616df4caf21f5754</br>https://plnkr.co/plunk/2e7c98255ed8b02a616df4caf21f5754</br>https://plnkr.co/edit/97662ea4f0dbc367be91c8020ca6dbea</br>https://plnkr.co/plunk/97662ea4f0dbc367be91c8020ca6dbea</br>https://plnkr.co/edit/e6b8851d6adcad3034f74a12676c1436</br>https://plnkr.co/plunk/e6b8851d6adcad3034f74a12676c1436</br>https://plnkr.co/edit/b1865e6c6a95b1570cbf0a21aa9d723f</br>https://plnkr.co/plunk/b1865e6c6a95b1570cbf0a21aa9d723f</br>https://plnkr.co/edit/3b074caf64f3e6195796917925a740cf</br>https://plnkr.co/plunk/3b074caf64f3e6195796917925a740cf</br>https://plnkr.co/edit/1f054b793c1103acb4c71bd591a5b064</br>https://plnkr.co/plunk/1f054b793c1103acb4c71bd591a5b064</br>https://plnkr.co/edit/b78836445d946467809305924141d82a</br>https://plnkr.co/plunk/b78836445d946467809305924141d82a</br>https://plnkr.co/edit/9c8c695729c40e7f5d4effe9e9f87790</br>https://plnkr.co/plunk/9c8c695729c40e7f5d4effe9e9f87790</br>https://plnkr.co/edit/1ba99b221d1b311a901a5e56e13de262</br>https://plnkr.co/plunk/1ba99b221d1b311a901a5e56e13de262</br>https://plnkr.co/edit/202cd84618d7228f545601c4b1d84379</br>https://plnkr.co/plunk/202cd84618d7228f545601c4b1d84379</br>https://plnkr.co/edit/46dbd95ca38d5d19f9b44d98956e418b</br>https://plnkr.co/plunk/46dbd95ca38d5d19f9b44d98956e418b</br>https://plnkr.co/edit/a800b1b25b879f13c85bd25a4cd8786f</br>https://plnkr.co/plunk/a800b1b25b879f13c85bd25a4cd8786f</br>https://plnkr.co/edit/892b4ab0549c4e3d9012a7fc80f2510d</br>https://plnkr.co/plunk/892b4ab0549c4e3d9012a7fc80f2510d</br>https://plnkr.co/edit/3e0a03eb1b389dc4c1a26e4e7682e574</br>https://plnkr.co/plunk/3e0a03eb1b389dc4c1a26e4e7682e574</br>https://plnkr.co/edit/7051b71669c2a6b6f4d1d56ccc6130d2</br>https://plnkr.co/plunk/7051b71669c2a6b6f4d1d56ccc6130d2</br>https://plnkr.co/edit/462e66c17b02a43e0346f07d2c059e9c</br>https://plnkr.co/plunk/462e66c17b02a43e0346f07d2c059e9c</br>https://plnkr.co/edit/961063840163c8f79327035b0424fa8f</br>https://plnkr.co/plunk/961063840163c8f79327035b0424fa8f</br>https://plnkr.co/edit/b2617509d7ed0f06cfffb828c454699e</br>https://plnkr.co/plunk/b2617509d7ed0f06cfffb828c454699e</br>https://plnkr.co/edit/f51b8b2f80515640345e7ff9e8d6e282</br>https://plnkr.co/plunk/f51b8b2f80515640345e7ff9e8d6e282</br>https://plnkr.co/edit/f90c444ec6e978c93707f95821719ca6</br>https://plnkr.co/plunk/f90c444ec6e978c93707f95821719ca6</br>https://plnkr.co/edit/3f4782dc7be2f0a50a4025793bc390a3</br>https://plnkr.co/plunk/3f4782dc7be2f0a50a4025793bc390a3</br>https://plnkr.co/edit/76c55fd51773054c695e565c9ca5ce3d</br>https://plnkr.co/plunk/76c55fd51773054c695e565c9ca5ce3d</br>https://plnkr.co/edit/14fd7df901e3cd3ca29da2e19cdbd62e</br>https://plnkr.co/plunk/14fd7df901e3cd3ca29da2e19cdbd62e</br>https://plnkr.co/edit/1e6cbd810eefcada70305a6c593def3b</br>https://plnkr.co/plunk/1e6cbd810eefcada70305a6c593def3b</br>https://plnkr.co/edit/f34db09c7ee47a5dacf024ebc9a36121</br>https://plnkr.co/plunk/f34db09c7ee47a5dacf024ebc9a36121</br>https://plnkr.co/edit/a10d07c0e95b9515bb857eed8bcf464d</br>https://plnkr.co/plunk/a10d07c0e95b9515bb857eed8bcf464d</br>https://plnkr.co/edit/14feb3e2c4966094e97a2e21e5dd8ac6</br>https://plnkr.co/plunk/14feb3e2c4966094e97a2e21e5dd8ac6</br>https://plnkr.co/edit/d6ed5edca0b751a1f7bbc56c0976a031</br>https://plnkr.co/plunk/d6ed5edca0b751a1f7bbc56c0976a031</br>https://plnkr.co/edit/877e202388d75e1b6090a4de7b3f2678</br>https://plnkr.co/plunk/877e202388d75e1b6090a4de7b3f2678</br>https://plnkr.co/edit/8c9e4dbfea850c3f184dc3529f297d7d</br>https://plnkr.co/plunk/8c9e4dbfea850c3f184dc3529f297d7d</br>https://plnkr.co/edit/6b200395753a8496e43620bd5379ed0e</br>https://plnkr.co/plunk/6b200395753a8496e43620bd5379ed0e</br>https://plnkr.co/edit/fd78089d38478aadc176aa34e308d29e</br>https://plnkr.co/plunk/fd78089d38478aadc176aa34e308d29e</br>https://plnkr.co/edit/d16a1df90d3a17a38347ad5518a8d2ac</br>https://plnkr.co/plunk/d16a1df90d3a17a38347ad5518a8d2ac</br>https://plnkr.co/edit/307a9144eb65af42028faf9727405dd5</br>https://plnkr.co/plunk/307a9144eb65af42028faf9727405dd5</br>https://plnkr.co/edit/b6cf7ecdc91c814253ee70fd77286278</br>https://plnkr.co/plunk/b6cf7ecdc91c814253ee70fd77286278</br>https://plnkr.co/edit/7881fcd96c51b8658b97739e16a92442</br>https://plnkr.co/plunk/7881fcd96c51b8658b97739e16a92442</br>https://plnkr.co/edit/988f76e8aa2cecf380de24bd57f9f01d</br>https://plnkr.co/plunk/988f76e8aa2cecf380de24bd57f9f01d</br>https://plnkr.co/edit/170564de5a3ab093b9f78db7d622ed2a</br>https://plnkr.co/plunk/170564de5a3ab093b9f78db7d622ed2a</br>https://plnkr.co/edit/ded51f37bcdafe664f8563c0ce7d6da9</br>https://plnkr.co/plunk/ded51f37bcdafe664f8563c0ce7d6da9</br>https://plnkr.co/edit/56d1aae5bdb7130d568d479db0e3b7d8</br>https://plnkr.co/plunk/56d1aae5bdb7130d568d479db0e3b7d8</br>https://plnkr.co/edit/4e2a50bdcb75373a0f5ca4b76f761ec7</br>https://plnkr.co/plunk/4e2a50bdcb75373a0f5ca4b76f761ec7</br>https://plnkr.co/edit/a49112449d5c6188bbc7d75a068858dd</br>https://plnkr.co/plunk/a49112449d5c6188bbc7d75a068858dd</br>https://plnkr.co/edit/e0999a77fa70f264229ab32be103bfd9</br>https://plnkr.co/plunk/e0999a77fa70f264229ab32be103bfd9</br>https://plnkr.co/edit/8255d66ac02e9f09a2622eac3af8e733</br>https://plnkr.co/plunk/8255d66ac02e9f09a2622eac3af8e733</br>https://plnkr.co/edit/3abc5fa3b644c0495030a61d9a59e782</br>https://plnkr.co/plunk/3abc5fa3b644c0495030a61d9a59e782</br>https://plnkr.co/edit/46afa1a383c9586de8cf0d316d3185bd</br>https://plnkr.co/plunk/46afa1a383c9586de8cf0d316d3185bd</br>https://plnkr.co/edit/1459069527701b925e3f90b02e40a1af</br>https://plnkr.co/plunk/1459069527701b925e3f90b02e40a1af</br>https://plnkr.co/edit/619318ccf3154ebab0bf7c2f0fd11014</br>https://plnkr.co/plunk/619318ccf3154ebab0bf7c2f0fd11014</br>https://plnkr.co/edit/483c33c8eb220bd619fe769c14bcac2c</br>https://plnkr.co/plunk/483c33c8eb220bd619fe769c14bcac2c</br>https://plnkr.co/edit/7674fe0aba9206bf0c81c9a4b5573424</br>https://plnkr.co/plunk/7674fe0aba9206bf0c81c9a4b5573424</br>https://plnkr.co/edit/789dde1762a24aab2a177ce03567220e</br>https://plnkr.co/plunk/789dde1762a24aab2a177ce03567220e</br>https://plnkr.co/edit/738a2dbb478e6862db5e2267c2f20073</br>https://plnkr.co/plunk/738a2dbb478e6862db5e2267c2f20073</br>https://plnkr.co/edit/f2faf9c2310a74bc21f4e54356f7055e</br>https://plnkr.co/plunk/f2faf9c2310a74bc21f4e54356f7055e</br>https://plnkr.co/edit/58ee05a94ecb1251df007f8702875010</br>https://plnkr.co/plunk/58ee05a94ecb1251df007f8702875010</br>https://plnkr.co/edit/864f1b06510be7da2fa550ce02d36b13</br>https://plnkr.co/plunk/864f1b06510be7da2fa550ce02d36b13</br>https://plnkr.co/edit/8a43be034ce55bf3c1dace63924cc8ce</br>https://plnkr.co/plunk/8a43be034ce55bf3c1dace63924cc8ce</br>https://plnkr.co/edit/98fbb4fea8469d148b596215a2e38eb7</br>https://plnkr.co/plunk/98fbb4fea8469d148b596215a2e38eb7</br>https://plnkr.co/edit/e18eb4d872094b1dcd9d9f9b56b4814e</br>https://plnkr.co/plunk/e18eb4d872094b1dcd9d9f9b56b4814e</br>https://plnkr.co/edit/6357024c264884e7a4047f7fe9f7bef1</br>https://plnkr.co/plunk/6357024c264884e7a4047f7fe9f7bef1</br>https://plnkr.co/edit/6a4fd6c7b21b140f5c67832b9b52b5fa</br>https://plnkr.co/plunk/6a4fd6c7b21b140f5c67832b9b52b5fa</br>https://plnkr.co/edit/f0db69751eaaaded982b424c300a185e</br>https://plnkr.co/plunk/f0db69751eaaaded982b424c300a185e</br>https://plnkr.co/edit/9f22923cbb79036f6d2fb137ee200144</br>https://plnkr.co/plunk/9f22923cbb79036f6d2fb137ee200144</br>https://plnkr.co/edit/4757997933e198445b30183f255576b6</br>https://plnkr.co/plunk/4757997933e198445b30183f255576b6</br>https://plnkr.co/edit/500275e2a5b353633172eeba9035a153</br>https://plnkr.co/plunk/500275e2a5b353633172eeba9035a153</br>https://plnkr.co/edit/11a01eefbb61f89ae434ba4a624511f3</br>https://plnkr.co/plunk/11a01eefbb61f89ae434ba4a624511f3</br>https://plnkr.co/edit/3aa8ddf451fc7e294aa7b6d8ea582070</br>https://plnkr.co/plunk/3aa8ddf451fc7e294aa7b6d8ea582070</br>https://plnkr.co/edit/c6c9eee7af3762d3b4ea9ab15097cc2b</br>https://plnkr.co/plunk/c6c9eee7af3762d3b4ea9ab15097cc2b</br>https://plnkr.co/edit/212c92eb6c8d10cf69afd513ff23ab7e</br>https://plnkr.co/plunk/212c92eb6c8d10cf69afd513ff23ab7e</br>https://plnkr.co/edit/0f931cd3c38cfc8d947c70055327eaf1</br>https://plnkr.co/plunk/0f931cd3c38cfc8d947c70055327eaf1</br>https://plnkr.co/edit/63f97f8ae3bfcaa48040fea01b14bd5a</br>https://plnkr.co/plunk/63f97f8ae3bfcaa48040fea01b14bd5a</br>https://plnkr.co/edit/3ab8cae034d7c1a1edda62dcfc4896c0</br>https://plnkr.co/plunk/3ab8cae034d7c1a1edda62dcfc4896c0</br>https://plnkr.co/edit/02b8d42552f9df35e58a2ff5356e560c</br>https://plnkr.co/plunk/02b8d42552f9df35e58a2ff5356e560c</br>https://plnkr.co/edit/6ca1282eec1817b1ba388ef01565753c</br>https://plnkr.co/plunk/6ca1282eec1817b1ba388ef01565753c</br>https://plnkr.co/edit/b40c839c1eef028219ae698661e240ba</br>https://plnkr.co/plunk/b40c839c1eef028219ae698661e240ba</br>https://plnkr.co/edit/27fabd3aeeee637b77456418034a1727</br>https://plnkr.co/plunk/27fabd3aeeee637b77456418034a1727</br>https://plnkr.co/edit/1ecf655216764323908dc18bf17075a4</br>https://plnkr.co/plunk/1ecf655216764323908dc18bf17075a4</br>https://plnkr.co/edit/2ff221d7e2df375f4e6beb93f2a53c34</br>https://plnkr.co/plunk/2ff221d7e2df375f4e6beb93f2a53c34</br>https://plnkr.co/edit/b6e146819f3e0f5dba88525b093c7a35</br>https://plnkr.co/plunk/b6e146819f3e0f5dba88525b093c7a35</br>https://plnkr.co/edit/fadf00a9106affc945dab3e0e9aaa056</br>https://plnkr.co/plunk/fadf00a9106affc945dab3e0e9aaa056</br>https://plnkr.co/edit/8f0d1b8785f031c1808c07d679fbe552</br>https://plnkr.co/plunk/8f0d1b8785f031c1808c07d679fbe552</br>https://plnkr.co/edit/3fdab8b50b0ddc3cb2daf8213c2ae73b</br>https://plnkr.co/plunk/3fdab8b50b0ddc3cb2daf8213c2ae73b</br>https://plnkr.co/edit/ef23b7baa80563ec11f3b36e74638f67</br>https://plnkr.co/plunk/ef23b7baa80563ec11f3b36e74638f67</br>https://plnkr.co/edit/fc6d1a0bcfff89553c086d27fd725f46</br>https://plnkr.co/plunk/fc6d1a0bcfff89553c086d27fd725f46</br>https://plnkr.co/edit/931a2378abbe69c2e75b71f6d6cd8724</br>https://plnkr.co/plunk/931a2378abbe69c2e75b71f6d6cd8724</br>https://plnkr.co/edit/aaa533014d4241a1c6c5dbc8ab9ec59b</br>https://plnkr.co/plunk/aaa533014d4241a1c6c5dbc8ab9ec59b</br>https://plnkr.co/edit/b23a54a0b08e7f81e449595ca823d38e</br>https://plnkr.co/plunk/b23a54a0b08e7f81e449595ca823d38e</br>https://plnkr.co/edit/1d2a1786b8a6910c22b790592075392d</br>https://plnkr.co/plunk/1d2a1786b8a6910c22b790592075392d</br>

