# 搜索与索引指南 (Search & Indexing Guide)

搜索功能允许你使用自然语言查询、精确关键词或视觉场景描述来查找视频中的特定时刻。

## 前提条件 (Prerequisites)

视频**必须先进行索引**才能被搜索。索引操作对每个视频、每种索引类型只需执行一次。

## 索引 (Indexing)

### 口语索引 (Spoken Word Index)

对视频的转录音频内容建立索引，用于语义和关键词搜索：

```python
video = coll.get_video(video_id)

# force=True makes indexing idempotent — skips if already indexed
video.index_spoken_words(force=True)
```

这会转录音频轨道并构建一个可搜索的口语内容索引。语义搜索和关键词搜索都需要此步骤。

**参数 (Parameters):**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `language_code` | `str\|None` | `None` | 视频的语言代码 |
| `segmentation_type` | `SegmentationType` | `SegmentationType.sentence` | 分段类型（`sentence` 或 `llm`） |
| `force` | `bool` | `False` | 设为 `True` 可跳过已索引的视频（避免"已存在"错误） |
| `callback_url` | `str\|None` | `None` | 用于异步通知的 Webhook URL |

### 场景索引 (Scene Index)

通过生成场景的 AI 描述来索引视觉内容。与口语索引类似，如果场景索引已存在则会抛出错误。从错误信息中提取现有的 `scene_index_id`。

```python
import re
from videodb import SceneExtractionType

try:
    scene_index_id = video.index_scenes(
        extraction_type=SceneExtractionType.shot_based,
        prompt="Describe the visual content, objects, actions, and setting in this scene.",
    )
except Exception as e:
    match = re.search(r"id\s+([a-f0-9]+)", str(e))
    if match:
        scene_index_id = match.group(1)
    else:
        raise
```

**提取类型 (Extraction types):**

| Type | Description | Best For |
|------|-------------|----------|
| `SceneExtractionType.shot_based` | 按镜头切换点分割 | 通用场景、动作内容 |
| `SceneExtractionType.time_based` | 按固定时间间隔分割 | 均匀采样、长时间静态内容 |
| `SceneExtractionType.transcript` | 基于转录片段分割 | 语音驱动的场景边界 |

**`time_based` 的参数 (Parameters for `time_based`):**

```python
video.index_scenes(
    extraction_type=SceneExtractionType.time_based,
    extraction_config={"time": 5, "select_frames": ["first", "last"]},
    prompt="Describe what is happening in this scene.",
)
```

## 搜索类型 (Search Types)

### 语义搜索 (Semantic Search)

对口语内容进行自然语言查询匹配：

```python
from videodb import SearchType

results = video.search(
    query="explaining the benefits of machine learning",
    search_type=SearchType.semantic,
)
```

返回口语内容与查询语义匹配的排名分段结果。

### 关键词搜索 (Keyword Search)

在转录音频中进行精确词条匹配：

```python
results = video.search(
    query="artificial intelligence",
    search_type=SearchType.keyword,
)
```

返回包含精确关键词或短语的分段内容。

### 场景搜索 (Scene Search)

对已索引的场景描述进行视觉内容查询。需要事先调用 `index_scenes()`。

`index_scenes()` 返回一个 `scene_index_id`。将其传递给 `video.search()` 可定位特定的场景索引（当视频有多个场景索引时尤为重要）：

```python
from videodb import SearchType, IndexType
from videodb.exceptions import InvalidRequestError

# Search using semantic search against the scene index.
# Use score_threshold to filter low-relevance noise (recommended: 0.3+).
try:
    results = video.search(
        query="person writing on a whiteboard",
        search_type=SearchType.semantic,
        index_type=IndexType.scene,
        scene_index_id=scene_index_id,
        score_threshold=0.3,
    )
    shots = results.get_shots()
except InvalidRequestError as e:
    if "No results found" in str(e):
        shots = []
    else:
        raise
```

**重要说明 (Important notes):**

- 使用 `SearchType.semantic` 搭配 `index_type=IndexType.scene` — 这是最可靠的组合，适用于所有方案。
- `SearchType.scene` 也存在，但可能在某些方案上不可用（例如免费版）。建议优先使用 `SearchType.semantic` 搭配 `IndexType.scene`。
- `scene_index_id` 参数是可选的。如果省略，搜索将针对视频上的所有场景索引执行。传递该参数可定位特定索引。
- 你可以为每个视频创建多个场景索引（使用不同的提示词或提取类型），并通过 `scene_index_id` 独立搜索它们。

### 带元数据过滤的场景搜索 (Scene Search with Metadata Filtering)

在使用自定义元数据对场景建立索引时，可以将语义搜索与元数据过滤结合使用：

```python
from videodb import SearchType, IndexType

results = video.search(
    query="a skillful chasing scene",
    search_type=SearchType.semantic,
    index_type=IndexType.scene,
    scene_index_id=scene_index_id,
    filter=[{"camera_view": "road_ahead"}, {"action_type": "chasing"}],
)
```

关于自定义元数据索引和过滤搜索的完整示例，请参考 [scene_level_metadata_indexing cookbook](https://github.com/video-db/videodb-cookbook/blob/main/quickstart/scene_level_metadata_indexing.ipynb)。

## 处理搜索结果 (Working with Results)

### 获取镜头片段 (Get Shots)

访问各个结果分段：

```python
results = video.search("your query")

for shot in results.get_shots():
    print(f"Video: {shot.video_id}")
    print(f"Start: {shot.start:.2f}s")
    print(f"End: {shot.end:.2f}s")
    print(f"Text: {shot.text}")
    print("---")
```

### 播放合成结果 (Play Compiled Results)

将所有匹配的分段作为单个合成视频流播放：

```python
results = video.search("your query")
stream_url = results.compile()
results.play()  # opens compiled stream in browser
```

### 提取剪辑片段 (Extract Clips)

下载或流式播放特定的结果分段：

```python
for shot in results.get_shots():
    stream_url = shot.generate_stream()
    print(f"Clip: {stream_url}")
```

## 跨集合搜索 (Cross-Collection Search)

搜索集合中所有视频：

```python
coll = conn.get_collection()

# Search across all videos in the collection
results = coll.search(
    query="product demo",
    search_type=SearchType.semantic,
)

for shot in results.get_shots():
    print(f"Video: {shot.video_id} [{shot.start:.1f}s - {shot.end:.1f}s]")
```

> **注意 (Note):** 集合级别的搜索仅支持 `SearchType.semantic`。在 `coll.search()` 中使用 `SearchType.keyword` 或 `SearchType.scene` 会抛出 `NotImplementedError`。关键词或场景搜索请改用单个视频上的 `video.search()`。

## 搜索与合成 (Search + Compile)

对视频建立索引、搜索并将匹配的分段合成为单个可播放流：

```python
video.index_spoken_words(force=True)
results = video.search(query="your query", search_type=SearchType.semantic)
stream_url = results.compile()
print(stream_url)
```

## 使用技巧 (Tips)

- **一次索引，多次搜索 (Index once, search many times)**：索引是开销较大的操作。索引完成后，搜索速度很快。
- **组合索引类型 (Combine index types)**：同时索引口语内容和场景，可对同一视频启用所有搜索类型。
- **优化查询语句 (Refine queries)**：语义搜索在处理描述性的自然语言短语时效果最佳，而非单个关键词。
- **精确搜索用关键词 (Use keyword search for precision)**：当需要精确词条匹配时，关键词搜索可以避免语义漂移。
- **处理"未找到结果" (Handle "No results found")**：当没有匹配结果时，`video.search()` 会抛出 `InvalidRequestError`。始终将搜索调用包裹在 try/except 中，并将 `"No results found"` 视为空结果集处理。
- **过滤场景搜索噪声 (Filter scene search noise)**：语义场景搜索对于模糊查询可能会返回低相关性结果。使用 `score_threshold=0.3`（或更高）来过滤噪声。
- **幂等索引 (Idempotent indexing)**：使用 `index_spoken_words(force=True)` 安全地重新索引。`index_scenes()` 没有 `force` 参数——请将其包裹在 try/except 中，并通过 `re.search(r"id\s+([a-f0-9]+)", str(e))` 从错误信息中提取现有的 `scene_index_id`。
