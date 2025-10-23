# EPUB Reader Architecture

## Overview

This document outlines the architecture for building an EPUB reader application using the Thoth EPUB library and Bubbletea TUI framework. The design follows modern Go practices with clean architecture, proper separation of concerns, and maintainable design.

## Understanding Go Interfaces

Interfaces in Go are a powerful way to define contracts between different parts of your code. Think of them as "specifications" that types can implement.

### The Basic Concept

Instead of depending on concrete types, your code depends on **behaviors** defined by interfaces. This is called **dependency inversion**.

**Example:**
```go
// Instead of this (tight coupling):
type EPUBService struct {
    thoth *thoth.Reader
}

// Do this (loose coupling):
type EPUBService interface {
    OpenBook(path string) (*Book, error)
    GetChapter(book *Book, index int) (*Chapter, error)
}

type ThothService struct {
    // implementation details
}

func (t *ThothService) OpenBook(path string) (*Book, error) {
    // actual implementation using thoth library
}
```

### Why This Matters for Your EPUB Reader

1. **Testability**: You can create mock implementations for testing
2. **Flexibility**: Easy to swap implementations (e.g., different EPUB libraries)
3. **Maintainability**: Changes to one part don't break others
4. **Composition**: Build complex behaviors from simple interfaces

### Real-World Example in Your Architecture

```go
type ContentRenderer interface {
    RenderHTML(content []byte, width int) (RenderedContent, error)
    RenderText(content []byte, width int) (RenderedContent, error)
}

// Multiple implementations possible:
type HTMLRenderer struct{}      // Full HTML parsing
type PlainTextRenderer struct{} // Simple text rendering
type MockRenderer struct{}      // For testing
```

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    EPUB Reader Application                  │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Bubbletea │  │   Domain    │  │   Infrastructure    │  │
│  │     TUI     │  │   Models    │  │     Services        │  │
│  │             │  │             │  │                     │  │
│  │ • UI Models │  │ • Book      │  │ • EPUB Parser       │  │
│  │ • Commands  │  │ • Chapter   │  │ • Content Renderer  │  │
│  │ • Messages  │  │ • Bookmark  │  │ • File Manager      │  │
│  │ • Highlight │  │             │  │ • Highlight Service │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Config    │  │   Storage   │  │   External Deps     │  │
│  │             │  │             │  │                     │  │
│  │ • Settings  │  │ • Progress  │  │ • Thoth Library     │  │
│  │ • Themes    │  │ • Bookmarks │  │ • HTML Parser       │  │
│  │ • Highlight │  │ • Highlight │  │                     │  │
│  └─────────────┘  │   Progress  │  └─────────────────────┘  │
└───────────────────┴─────────────┴───────────────────────────┘
```

## Text Highlighting Feature for Subvocalization Prevention

### Feature Overview

Subvocalization is when readers silently pronounce words as they read. The highlighting feature helps by guiding the reader's pace through visual cues that highlight text chunks sequentially.

### Feature Requirements

**Core Functionality:**
- Highlight text chunks (words/phrases) sequentially
- Configurable highlighting speed/pacing
- Pause/resume highlighting
- Different highlighting modes (word-by-word, phrase-by-phrase)

**User Experience:**
- Non-intrusive visual feedback
- Customizable highlight colors/styles
- Speed adjustment controls
- Progress tracking within chapters

### Architectural Integration

#### Extended Domain Models

```go
type HighlightConfig struct {
    Mode        HighlightMode // Word, Phrase, Sentence
    Speed       time.Duration // Time per highlight
    Style       HighlightStyle // Color, underline, etc.
    AutoAdvance bool
}

type HighlightState struct {
    CurrentChunk  TextChunk
    IsActive      bool
    Progress      float64 // 0.0 to 1.0
    Speed         time.Duration
}

type TextChunk struct {
    StartOffset int
    EndOffset   int
    Text        string
    Type        ChunkType // Word, Phrase, Sentence
}
```

#### New Service Interface

```go
type HighlightService interface {
    StartHighlighting(chapter *Chapter, config HighlightConfig) error
    StopHighlighting() error
    PauseHighlighting() error
    ResumeHighlighting() error
    AdjustSpeed(newSpeed time.Duration) error
    GetCurrentChunk() (*TextChunk, error)
}
```

#### Enhanced Content Renderer

```go
type ContentRenderer interface {
    RenderHTML(content []byte, width int) (RenderedContent, error)
    RenderText(content []byte, width int) (RenderedContent, error)
    // New methods for highlighting
    RenderWithHighlight(content []byte, highlight *TextChunk, width int) (RenderedContent, error)
    ChunkText(content []byte, mode ChunkMode) ([]TextChunk, error)
}
```

## Core Components

### 1. Domain Layer (Business Logic)

#### Book Model
```go
type Book struct {
    ID          string
    Title       string
    Author      string
    Chapters    []Chapter
    TOC         []TOCEntry
    CurrentPos  Position
    Metadata    BookMetadata
}

type Chapter struct {
    ID       string
    Title    string
    Content  RenderedContent
    Position int
}

type Position struct {
    ChapterIndex int
    ScrollOffset int
    WordOffset   int
}
```

**Key Design Decisions**:
- Use value objects for immutable data (Position, Metadata)
- Separate raw EPUB data from rendered content
- Include progress tracking for reading state

### 2. Infrastructure Layer (External Concerns)

#### EPUB Service (wraps Thoth)
```go
type EPUBService interface {
    OpenBook(path string) (*Book, error)
    GetChapter(book *Book, index int) (*Chapter, error)
    GetTOC(book *Book) ([]TOCEntry, error)
    CloseBook(book *Book) error
}
```

#### Content Renderer
```go
type ContentRenderer interface {
    RenderHTML(htmlContent []byte, width int) (RenderedContent, error)
    RenderText(textContent []byte, width int) (RenderedContent, error)
}
```

**Key Design Decisions**:
- Interface-based design for testability
- Separate content parsing from rendering
- Handle both HTML and plain text content

### 3. Presentation Layer (Bubbletea TUI)

#### Main Model Structure
```go
type Model struct {
    // State
    currentView ViewType
    book        *Book
    config      *Config

    // UI Components
    reader      ReaderModel
    toc         TOCModel
    search      SearchModel
    bookmarks   BookmarksModel

    // Services
    epubSvc     EPUBService
    renderer    ContentRenderer
    storage     StorageService
    highlightSvc HighlightService // New

    // Highlighting state
    highlightState  HighlightState
    highlightConfig HighlightConfig
}
```

#### View Types
```go
type ViewType int
const (
    ViewReader ViewType = iota
    ViewTOC
    ViewSearch
    ViewBookmarks
    ViewSettings
)
```

## Data Flow & State Management

### Bubbletea Update Loop

```
User Input → Message → Update() → New Model → View() → Render
     ↑                                                    ↓
     └──────────── Command Execution ─────────────────────┘
```

### Key Messages
```go
type Msg interface {
    // Navigation
    NextChapter()
    PrevChapter()
    JumpToChapter(index int)

    // Content
    ScrollDown(lines int)
    ScrollUp(lines int)
    PageDown()
    PageUp()

    // Features
    ToggleTOC()
    Search(query string)
    AddBookmark()

    // Highlighting (New)
    StartHighlighting(config HighlightConfig)
    StopHighlighting()
    HighlightTick() // For timed progression
    AdjustHighlightSpeed(speed time.Duration)
    HighlightChunk(chunk TextChunk)

    // System
    WindowResize(width, height int)
    LoadBook(path string)
}
```

### State Management Strategy

**Optimistic Updates**: UI updates immediately, with error handling for failed operations.

**Lazy Loading**: Only load chapter content when needed, with prefetching for adjacent chapters.

**Progress Persistence**: Save reading position on chapter changes and application exit.

## Content Rendering Strategy

### HTML to Terminal Conversion

**Challenges**:
- HTML content needs to be converted to terminal-friendly text
- Handle tables, lists, formatting
- Maintain readability in fixed-width terminal

**Approach**:
1. **Parse HTML** using `golang.org/x/net/html`
2. **Extract text content** while preserving structure
3. **Apply terminal formatting** (bold, italic via ANSI codes)
4. **Handle line wrapping** and pagination
5. **Cache rendered content** to avoid re-processing

### Rendering Pipeline

```
Raw HTML → HTML Parser → Text Extractor → Formatter → Pager → Display
```

## Configuration & Storage

### Configuration Management

#### Config Structure
```go
type Config struct {
    Theme         Theme
    ReadingSpeed  int // WPM for progress calculation
    AutoSave      bool
    LineSpacing   int
    WordWrap      bool
    ShowProgress  bool
    Highlight     HighlightConfig // New
}

type Theme struct {
    Background string
    Foreground string
    Accent     string
    Selection  string
}
```

### Storage Strategy
- **JSON files** for user preferences and bookmarks
- **SQLite** for reading progress and book metadata
- **In-memory cache** for frequently accessed content
- **Highlight progress** stored with reading progress

## Error Handling & Resilience

### Error Types
```go
type ReaderError struct {
    Type    ErrorType
    Message string
    Context map[string]interface{}
}

type ErrorType int
const (
    ErrBookNotFound ErrorType = iota
    ErrInvalidEPUB
    ErrChapterNotFound
    ErrRenderingFailed
    ErrStorageFailed
    ErrHighlightingFailed // New
)
```

### Recovery Strategies
- **Graceful degradation**: Fall back to plain text if HTML rendering fails
- **Retry logic**: For transient errors (file access, parsing)
- **User feedback**: Clear error messages with recovery suggestions
- **Logging**: Structured logging for debugging

## Performance Considerations

### Memory Management
- **Streaming content**: Don't load entire books into memory
- **LRU cache**: For rendered chapters
- **Garbage collection hints**: For large EPUB files

### Rendering Optimization
- **Incremental rendering**: Only render visible content
- **Background processing**: Pre-render adjacent chapters
- **Font metrics caching**: Avoid recalculating text layout

## Testing Strategy

### Unit Tests
- Domain logic (position calculations, bookmark management)
- Content rendering (HTML parsing, text wrapping)
- Storage operations (progress saving/loading)
- Highlighting logic (text chunking, timing)

### Integration Tests
- Full EPUB loading and navigation
- UI interactions (keyboard navigation, view switching)
- Configuration persistence
- Highlighting workflow

### End-to-End Tests
- Complete reading workflows
- Error scenarios (corrupted files, missing chapters)
- Highlighting user journeys

## Modern Go Practices Applied

1. **Dependency Injection**: All services injected via interfaces
2. **Context Usage**: For cancellation and timeouts
3. **Structured Logging**: Using slog or zap
4. **Configuration**: Via environment variables and config files
5. **Metrics**: Optional telemetry for performance monitoring
6. **Graceful Shutdown**: Proper cleanup on exit
7. **Race Detection**: Comprehensive testing with `-race` flag

## Implementation Roadmap

### Phase 1: Core Infrastructure
- [ ] Set up project structure with clean architecture
- [ ] Implement EPUB service wrapper around Thoth
- [ ] Create basic content renderer
- [ ] Set up configuration management

### Phase 2: Basic Reader
- [ ] Implement main Bubbletea model and views
- [ ] Add chapter navigation and content display
- [ ] Implement basic scrolling and pagination

### Phase 3: Enhanced Features
- [ ] Add table of contents navigation
- [ ] Implement search functionality
- [ ] Add bookmarking system

### Phase 4: Text Highlighting Feature
- [ ] Implement text chunking logic
- [ ] Add highlighting service and state management
- [ ] Integrate highlighting controls into UI
- [ ] Add highlighting configuration and persistence

### Phase 5: Polish & Performance
- [ ] Optimize rendering performance
- [ ] Add comprehensive error handling
- [ ] Implement progress persistence
- [ ] Add themes and customization

This architecture provides a solid foundation that's maintainable, testable, and follows Go best practices. The separation of concerns makes it easy to modify individual components without affecting others, and the interface-based design allows for easy testing and future enhancements.
