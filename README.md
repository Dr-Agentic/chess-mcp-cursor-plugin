# Chess MCP — Cursor Plugin

Play, analyze, and study chess directly in Cursor with Stockfish 18 via the remote [Chess MCP](https://chess.specialized.live) server.

## Features
- Play games against Stockfish with adjustable strength (800–2800 Elo)
- Analyze any FEN or PGN position with centipawn/mate evaluation and principal variations
- Detect tactical motifs (forks, pins, hanging pieces, checks, back-rank threats)
- Render high-resolution chessboard images and convert between FEN, PGN, SAN, and UCI
- Sign in once with Google OAuth — free tier included automatically

## Connect in Cursor
Install this plugin from the Cursor Marketplace, or add the remote MCP server manually in Cursor MCP settings:

```json
{
  "mcpServers": {
    "chess-mcp": {
      "url": "https://chess.specialized.live/mcp"
    }
  }
}
```

Cursor will open your browser for Google Sign-In on first use.

## Links
- Homepage: https://chess.specialized.live
- Privacy Policy: https://chess.specialized.live/privacy
- Terms of Service: https://chess.specialized.live/terms
- Support: morsy@specialized.live
