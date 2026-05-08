{{description}}

---

_本拉取请求由当前项目的自动化工具生成。请根据你的仓库规范补充审查说明、测试结果或关联任务。_

{% if messages | length > 0 -%}
<details>
<summary>消息历史</summary>

{% for message in messages -%}
<details>
  <summary>{{message.role}}</summary>

```markdown
{{message.content}}
```
</details>
{% if message.role is containing("Assistant") -%}

---
{% endif -%}
{% endfor -%}

</details>
{% endif -%}
