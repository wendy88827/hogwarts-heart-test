# 霍格莫德心动来信

24道原创情境题、12位男性角色、六维相处偏好。结果包括同人恋爱契合度、三标签、心动点、相互印象、三条答题分析、雷达图、相遇场景、心动结局、建议、角色视角情书及独立结果图。

本项目是独立仓库，默认分支main，不关联友情测试的仓库历史。上一版十题方案已被替换；未使用的早期草稿仅保存在忽略的drafts目录。

## 开发

无依赖安装，Node.js 18+：

- `node build.cjs`：从src生成独立index.html。
- `node tests/check.cjs`：检查24题、12角色可达性、计分、完整答题与PNG导出流程。
- index.html可直接在浏览器打开。答题内容不上传，不调用AI或第三方资源。

## 内容与计分

六个维度各四题，选项0/1/3/4分，含反向顺序。各维归一化至0—100，与12条作者设计的角色故事偏好向量比较平均绝对距离，产生确定性的娱乐匹配分。分数不是现实恋爱概率，不是心理测量准确率。

人物恋爱行为、情书和结局是原创同人想象。所有角色设为成年人；斯内普路线不是师生关系；汤姆与伏地魔只设一个角色结果，不把控制或伤害解释为爱。相处节奏描述本次想象情境，不诊断依恋人格。

角色参考：https://www.harrypotter.com/features/who-would-be-your-wizarding-world-soulmate 、https://www.harrypotter.com/writing-by-jk-rowling/draco-malfoy 、https://www.harrypotter.com/writing-by-jk-rowling/remus-lupin 。题目、人物向量及同人剧情不是官方结论。

此前参考的虚拟情感课程问卷：https://posiedu.wjx.cn/vm/es01Tby.aspx 。最终版本已改为原创24情境题，未使用其题库或计分。

## 发布

GitHub Pages预览可选main和/(root)。正式商业交付前需确认托管商业用途条款及相关内容使用权。当前代码无支付或订单系统。
