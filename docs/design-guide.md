# 🎨 Design Guide & Visual Assets

## Brand Identity

### Color Palette

```
Primary Colors:
┌─────────────────────────────────────────┐
│ #6B46C1  Purple (Primary)               │
│ #9333EA  Purple Light                   │
│ #4C1D95  Purple Dark                    │
└─────────────────────────────────────────┘

Accent Colors:
┌─────────────────────────────────────────┐
│ #10B981  Green (Success/Approve)        │
│ #EF4444  Red (Reject/Error)             │
│ #3B82F6  Blue (LinkedIn/Info)           │
│ #F59E0B  Orange (Warning/Logging)       │
└─────────────────────────────────────────┘

Neutral Colors:
┌─────────────────────────────────────────┐
│ #1F2937  Text Dark                      │
│ #374151  Text Medium                    │
│ #6B7280  Text Light                     │
│ #F9FAFB  Background Light               │
│ #E5E7EB  Border                         │
└─────────────────────────────────────────┘
```

### Typography

```
Headings:
- Font: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto
- Weight: 700 (Bold)
- Sizes: 32px (H1), 24px (H2), 18px (H3)

Body:
- Font: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto
- Weight: 400 (Regular)
- Size: 15-16px
- Line Height: 1.6-1.8

Code/Monospace:
- Font: 'Monaco', 'Courier New', monospace
- Size: 11-12px
```

### Icons & Emojis

```
System Icons:
🌙 Moon (Brand Icon)
⏰ Clock (Schedule)
📥 Download (Fetch)
🧹 Broom (Clean)
🤖 Robot (AI)
📝 Document (Parse)
💾 Disk (Store)
📧 Email (Notification)
🔗 Link (Webhook)
✅ Check (Approve)
❌ Cross (Reject)
💼 Briefcase (LinkedIn)
📊 Chart (Logging)
🏁 Flag (End)
```

## Email Template Design

### Layout Structure

```
┌─────────────────────────────────────────┐
│         HEADER (Purple Gradient)        │
│  🌙 Moon Icon                           │
│  "LinkedIn Post Approval Request"       │
│  "Moonlit Studios Automation System"    │
└─────────────────────────────────────────┘
┌─────────────────────────────────────────┐
│         CONTENT AREA                     │
│  ┌─────────────────────────────────┐   │
│  │ Introduction Text                │   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │ POST 1 Card                      │   │
│  │ [Purple left border]             │   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │ POST 2 Card                      │   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │ POST 3 Card                      │   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │ Action Buttons                   │   │
│  │ [Approve] [Reject]               │   │
│  └─────────────────────────────────┘   │
└─────────────────────────────────────────┘
┌─────────────────────────────────────────┐
│         FOOTER (Light Gray)             │
│  System information & disclaimer         │
└─────────────────────────────────────────┘
```

### Button Styles

```css
Approve Button:
- Background: Linear gradient (#10B981 to #059669)
- Color: White
- Padding: 16px 32px
- Border Radius: 8px
- Shadow: 0 4px 6px rgba(0,0,0,0.1)
- Hover: Transform translateY(-2px)

Reject Button:
- Background: Linear gradient (#EF4444 to #DC2626)
- Color: White
- Same styling as Approve
```

### Post Card Design

```
┌─────────────────────────────────────────┐
│ [POST 1] Badge (Purple, rounded)        │
│                                         │
│ Post content here...                    │
│ Multiple lines of text                  │
│ With proper line spacing                │
│                                         │
└─────────────────────────────────────────┘
  ↑
  Purple left border (4px)
  Light gray background (#F9FAFB)
  Rounded corners (8px)
  Subtle shadow
```

## Dashboard/Admin UI Concepts

### Workflow Status Dashboard

```
┌─────────────────────────────────────────────────────────┐
│  MOONLIT STUDIOS - AUTOMATION DASHBOARD                 │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  📊 STATISTICS                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐            │
│  │ Posts    │  │ Approval │  │ Rejection│            │
│  │ Generated│  │   Rate   │  │   Rate   │            │
│  │   45     │  │   85%    │  │   15%    │            │
│  └──────────┘  └──────────┘  └──────────┘            │
│                                                          │
│  📅 RECENT ACTIVITY                                     │
│  ┌──────────────────────────────────────────────┐      │
│  │ Nov 20, 2024 10:05 AM                        │      │
│  │ ✅ Post approved and published to LinkedIn    │      │
│  │    Post ID: urn:li:activity:123456           │      │
│  ├──────────────────────────────────────────────┤      │
│  │ Nov 18, 2024 10:03 AM                        │      │
│  │ ❌ Post rejected by approver                 │      │
│  └──────────────────────────────────────────────┘      │
│                                                          │
│  ⚙️ WORKFLOW STATUS                                     │
│  ┌──────────────────────────────────────────────┐      │
│  │ Status: ✅ Active                             │      │
│  │ Next Run: Nov 22, 2024 10:00 AM              │      │
│  │ Last Run: Nov 20, 2024 10:00 AM              │      │
│  └──────────────────────────────────────────────┘      │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

## Visual Hierarchy

### Information Architecture

```
Level 1: Primary Actions
├─> Approve/Reject buttons (most prominent)
└─> Post content (main focus)

Level 2: Secondary Information
├─> Post numbers (POST 1, POST 2, POST 3)
├─> Execution ID
└─> Timestamps

Level 3: Supporting Elements
├─> Header branding
├─> Footer information
└─> System messages
```

## Responsive Design Considerations

### Mobile View (< 600px)

```
- Single column layout
- Stacked buttons (full width)
- Reduced padding (20px instead of 40px)
- Smaller font sizes
- Touch-friendly button sizes (min 44px height)
```

### Tablet View (600px - 1024px)

```
- Two column layout for buttons
- Medium padding (30px)
- Standard font sizes
```

### Desktop View (> 1024px)

```
- Full width container (max 800px)
- Side-by-side buttons
- Generous padding (40px)
- Optimal reading width
```

## Animation & Interactions

### Button Hover States

```css
Default:
- transform: translateY(0)
- box-shadow: 0 4px 6px rgba(0,0,0,0.1)

Hover:
- transform: translateY(-2px)
- box-shadow: 0 6px 12px rgba(0,0,0,0.15)
- transition: 0.2s ease
```

### Loading States

```
When waiting for approval:
- Subtle pulse animation on webhook indicator
- "Waiting for approval..." message
- Progress indicator (optional)
```

## Accessibility Guidelines

### Color Contrast

```
- Text on white: Minimum 4.5:1 ratio
- Buttons: Minimum 3:1 ratio
- All interactive elements: Clear focus states
```

### Keyboard Navigation

```
- Tab order: Logical flow
- Focus indicators: Visible outlines
- Skip links: For screen readers
```

### Screen Reader Support

```
- Semantic HTML elements
- ARIA labels for buttons
- Alt text for icons (when used as images)
- Descriptive link text
```

## Brand Voice in Design

### Visual Tone

```
✨ Ethereal & Grounded
   - Soft gradients (moonlight-inspired)
   - Rounded corners (approachable)
   - Generous whitespace (breathing room)

🌙 Mystical & Professional
   - Purple palette (spiritual + tech)
   - Clean typography (readable)
   - Subtle shadows (depth without heaviness)

💫 Transformative & Reliable
   - Smooth transitions (flow)
   - Clear hierarchy (trust)
   - Consistent patterns (familiarity)
```

## Implementation Notes

### Email Client Compatibility

```
Tested on:
✅ Gmail (Web, iOS, Android)
✅ Outlook (Web, Desktop)
✅ Apple Mail
✅ Yahoo Mail

Considerations:
- Inline CSS (no external stylesheets)
- Table-based layouts (for Outlook)
- Fallback fonts
- Image alt text
```

### Print Styles

```css
@media print {
  - Hide action buttons
  - Show full post content
  - Remove backgrounds
  - Black text on white
}
```

---

**Design Philosophy:**
*"Every pixel should feel intentional, every interaction should feel magical, every approval should feel effortless."*

🌙 Built with intention

