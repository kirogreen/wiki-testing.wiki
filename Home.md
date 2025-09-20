# 小分子设计功能
计算/人工智能技术广泛应用于小分子药物发现的各个环节。包括靶点预测用于早期靶点的识别，基于AI的虚拟筛选以及分子生成用于命中化合物（Hit）的发现，基于AI的逆合成分析用于分子合成优化，基于AI的ADMET性质的预测用于先导化合物(Lead)的优化，最终找到活性强以及成药性质优良的临床候选分子（PCC）。

![ai_small_molecules.png](/api/sys/cms_text_library_file/read_file/117c3612bd39408298af079e676bb0fd)
## 1. 小分子结构处理
### 1.1 小分子结构的获得
#### 1.1.1 利用WeDraw在线绘制2D化学结构
登录WeMol系统后，在页面顶部导航栏找到化学结构编辑器WeDraw，点击图标并在弹出的结构编辑窗口中，用鼠标点击操作绘制化学结构，化学结构绘制完成后，在窗口下方点击Save按钮，输入保存的文件名称aspirin_wedraw.sdf，点击确认按钮，绘制的化学结构就保存到WeMol的私有数据集中。
![image.png](/api/sys/cms_text_library_file/read_file/6645b83212f1486686c3115334964f98)
![image.png](/api/sys/cms_text_library_file/read_file/509fe9ef45e54a7d81b1fc19d49219aa)
![image.png](/api/sys/cms_text_library_file/read_file/e7059a8f17504a11b893dbe1a9919f2a)

#### 1.1.2 利用WeView从PubChem下载化学结构
- [PubChem](https://pubchem.ncbi.nlm.nih.gov/)是美国国家健康研究院（NIH）开发维护的面向公众免费化合物数据库，是当前世界上最大的化合物数据库，包含大量化合物的结构信息、理化性质及生物活性、毒性和安全性数据，并提供详实的文献或专利支持。可以通过化合物名称搜索相应的结构信息并支持下载，每个化合物有一个PubChem CID，比如搜索aspirin，可以查询到aspirin的CID编号是2244。
![image.png](/api/sys/cms_text_library_file/read_file/6a1569d1b3e54bada327e671f3a05ca3)
- WeMol组件WeView支持通过CID号直接下载对应的化合物结构，点击顶部导航中的WeView图标，在WeView窗口中左侧导航找到File，在Download Structure中Source选择PubChem，PubChem ID 输入2244，点击OK按钮即可自动从PubChem下载aspirin分子的结构并显示出来，在数据中心的私有数据集中也可以查看到下载的SDF结构文件。
![image.png](/api/sys/cms_text_library_file/read_file/3dcca684a97b473498ce44810f3084e3)

#### 1.1.3 分子格式转换

小分子结构有多种格式，包括sdf、SMILES、pdb等，这些分子格式如何让相互转换？WeMol中有相应的小分子格式转换的工具，包括RDKit、AlphaConf等。当所得分子格式不满足模块输入要求，可以通过Format Conversion(Open Babel)或者Format Conversion (RDKit)模块进行格式转换。
![image.png](/api/sys/cms_text_library_file/read_file/a6d49fd7c8b64b80b97ce40646a798ce)

#### 1.1.4 生成分子结构
##### 1.1.4.1 REINVENT4
REINVENT4是一种用于分子生成的工具，它结合了强化学习和深度学习技术。通过不同的方法重新生成分子，REINVENT4可以设计新的化合物，探索化学空间，并优化分子性质。REINVENT4主要通过以下几种方法重新生成分子：支持多种分子生成方式:Reinvent-从头开始创造新分子，Libipvent:修饰一个骨架。Linkinvent-设计两个片段之间的lnker、Mal2Mol-在用户完义的相似度范周内优化分子。
![image.png](/api/sys/cms_text_library_file/read_file/b42c009ee58f49f8b299c85e2b3da4f1)
##### 1.1.4.2 Scaffold Constrained Generation
Scaffold Constrained Generation通过骨架限制的生成模型，可以限制骨架，指定优化部位，特异性的生成全新分子库。
![image.png](/api/sys/cms_text_library_file/read_file/3d6db7d71bc74d8f9f76d6406b7a5b75)
##### 1.1.4.3 De novo Generation (Moses)
De novo Generation (Moses)是随机类药分子生成模型，基于多种主流的分子生成模型，包括字符级循环神经网络，变分自编码器，以及对抗自编码器的分子生成模块。
![image.png](/api/sys/cms_text_library_file/read_file/0bc71febbd6a4adeace704fdd35fbfb4)

### 1.2 小分子3D构象生成
从结构编辑器画的分子结构一般是2D结构，包含的是分子中原子和键的拓扑连接信息，不适合直接用于分子模拟，如分子对接等计算任务，在进行分子模拟的时候往往需要分子的初始3D结构信息。WeMol中小分子构象搜索模块3D Conf Generation (AlphaConf)可用于生成小分子的3D构象。
#### 1.2.1 3D Conf Generation (AlphaConf)
- WeMol计算模块页面搜索3D Conf即可找到3D Conf Generation (AlphaConf)模块。
![image.png](/api/sys/cms_text_library_file/read_file/6ba5f826f4db4b62879323e9ebb3ec04)
- 点击模块图标，在提交页面选择数据中心WeDraw绘制的aspirin的2D结构文件aspirin_wedraw.sdf，MaxConf设置为1，表示只需要一个3D结构，如果需要对每个小分子生成多个构象，可改为更大值，比如20，表示每个分子将生成最多20个构象。Conformation File (SDF)是指定输出的3D构象文件的名称，默认ligands_conformations.sdf，可以保留默认名称，也可以修改，比如改为aspirin_3D.sdf，点击提交。其他参数可默认不变。
![image.png](/api/sys/cms_text_library_file/read_file/bdc17f493771479b8bf1feec5f42e847)
- 作业详情页中，报告部分可以直接查看3D结构，也可以在输出页面，点击输出文件或者点击3D按钮，通过WeView插件查看生成的3D结构。
![image.png](/api/sys/cms_text_library_file/read_file/2c12f416074242108bcdfa8df922671d)
![image.png](/api/sys/cms_text_library_file/read_file/6d980669d5b44551bf26d0ade755a11c)
#### 1.2.2 Small Molecule Minimization
Small Molecule Minimization是针对小分子结构进行能量最小化优化并得到优化后的3D结构。支持UFF和MMFF两种分子力场，支持SDG, ETDG, KDG, ETKDG四种构象采样方法，用于生成初始3D构象。
![图片.png](/api/sys/cms_text_library_file/read_file/60cb1d11afe345328a0bb3b458b31c68)
注意，该模块每个分子只输出一个能量最低构象。如果需要构象搜索推荐使用 3D Conf (AlphaConf)模块。

### 1.3 小分子过滤
#### 1.3.1 Property Filter
Property Filter根据小分子的性质进行过滤，包括基于相似度（2D 和 3D）、基于性质过滤、基于结构聚类和基于对接等方法。只需提供小分子的SDF文件文件，系统将自动对其进行性质分析和过滤。基于相似度的过滤可帮助找到与已知活性化合物相似的分子，基于性质过滤可筛选符合特定性质标准的分子，基于结构聚类可识别结构相似的分子族群，基于对接可评估分子与靶标的结合亲和性。这些过滤方法有助于缩小化合物库，提高发现潜在药物分子的效率。
![image.png](/api/sys/cms_text_library_file/read_file/7d9783903e52494e97add590320c9a62)
![image.png](/api/sys/cms_text_library_file/read_file/20eef47bcd184aa7ac148743c1ca0f85)
#### 1.3.2 PAINS Filter
PAINS Filter用于过滤小分子中含有的PAINS（Pan-Assay INterference compoundS）片段。只需提供小分子的SDF或者SMILES文件，选择输出类型，系统将检测其中是否包含已知的PAINS片段，并输出包含假阳性和不包含假阳性片段的SDF文件。这些片段可能导致假阳性结果或其他不良影响。通过PAINS过滤，可以排除这些有潜在问题的片段，提高筛选出具有良好药物性质的化合物的准确性和可靠性。
![image.png](/api/sys/cms_text_library_file/read_file/3cb00d5f62994667b76879762ef87129)
![image.png](/api/sys/cms_text_library_file/read_file/f78725d43a1f40cbb55c0d15e6058164)