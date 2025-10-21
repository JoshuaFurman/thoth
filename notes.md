# EPUB Reader Architecture

## Overview

This document outlines the architecture for building an EPUB reader application using the Thoth EPUB library and Bubbletea TUI framework. The design follows modern Go practices with clean architecture, proper separation of concerns, and maintainable design.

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
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Config    │  │   Storage   │  │   External Deps     │  │
│  │             │  │             │  │                     │  │
│  │ • Settings  │  │ • Progress  │  │ • Thoth Library     │  │
│  │ • Themes    │  │ • Bookmarks │  │ • HTML Parser       │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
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

### Integration Tests
- Full EPUB loading and navigation
- UI interactions (keyboard navigation, view switching)
- Configuration persistence

### End-to-End Tests
- Complete reading workflows
- Error scenarios (corrupted files, missing chapters)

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

### Phase 4: Polish & Performance
- [ ] Optimize rendering performance
- [ ] Add comprehensive error handling
- [ ] Implement progress persistence
- [ ] Add themes and customization

This architecture provides a solid foundation that's maintainable, testable, and follows Go best practices. The separation of concerns makes it easy to modify individual components without affecting others, and the interface-based design allows for easy testing and future enhancements.
