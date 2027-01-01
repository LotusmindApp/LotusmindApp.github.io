# LotusMind visual style

LotusMind should feel like a welcoming study nook: calm enough for focus, warm enough to feel personal, and playful without looking childish. Keep the lotus-and-cat mark as the main brand illustration. Use small line icons for controls and study tools rather than emoji.

## Colour

| Use | Colour |
| --- | --- |
| Main text | `#30272C` |
| Secondary text | `#71676B` |
| Page background | `#FFF9F3` |
| Raised surface | `#FFFDFB` |
| Primary pink | `#D75F7B` |
| Soft pink | `#F3A5B6` |
| Deep plum | `#493643` |
| Pastel study accents | Lemon `#F9EFC6`, lilac `#EEE5F7`, mint `#E3EEDB`, peach `#FAE3D8` |

Use the dark ink for text on pastel surfaces. Reserve pink for primary actions, selected states, and a few headline accents. Pastels distinguish feature areas; they are not status colours.

## Type and layout

- Use **Epilogue** for body text, navigation, labels, and controls.
- Use **DynaPuff** sparingly for the wordmark and expressive headings. Avoid it for paragraphs or dense app screens.
- Keep paragraphs short and readable, with generous line spacing. Use sentence case for section titles and body copy.
- Follow an 8-pixel spacing rhythm: 8, 16, 24, and 32 pixels for common gaps and padding.
- Use pill-shaped primary buttons, rounded feature cards (about 18–22 pixels), and soft borders. Shadows should be subtle and reserved for floating or raised content.
- Maintain clear hierarchy: one display heading, a short explanation, then a small number of focused actions or content cards.

## Illustration and interaction

- Keep the pixel-art lotus cat distinctive and use it as a hero illustration, not as a repeated decoration.
- Use simple, rounded outline icons at a consistent 20–24 pixel size. Match icon stroke to text colour and avoid mixing filled emoji, multicolour glyphs, and outline icons in the same control set.
- Use playful details selectively: a hand-drawn note, a small floral mark, or one pastel accent is enough for a screen.
- Keep motion brief and gentle. Prefer a small fade or lift on entry and a restrained pressed/hover response. Respect reduced-motion settings.
- Make the mobile layout single-column where space is tight. Preserve the same type scale, spacing rhythm, button priority, and colour roles rather than shrinking desktop cards.

## Flutter and Material 3

Keep Material 3 as the component backbone, then apply LotusMind's tokens through `ThemeData`. A starting point:

```dart
theme: ThemeData(
  useMaterial3: true,
  scaffoldBackgroundColor: const Color(0xFFFFF9F3),
  colorScheme: const ColorScheme.light(
    primary: Color(0xFFD75F7B),
    onPrimary: Colors.white,
    secondary: Color(0xFF493643),
    surface: Color(0xFFFFFDFB),
    onSurface: Color(0xFF30272C),
  ),
  fontFamily: 'Epilogue',
)
```

Register the supplied Epilogue and DynaPuff font files in `pubspec.yaml`. Use Epilogue as the app-wide font and apply DynaPuff only to selected display styles in `textTheme`. Style Material cards with the pastel surfaces, 18–22 pixel corners, and a faint outline. Keep filled buttons pink with white text, use Material 3's outlined buttons for secondary actions, and use matching outlined icons such as `Icons.menu_book_outlined`, `Icons.timer_outlined`, and `Icons.favorite_border`. Use `LayoutBuilder` or adaptive grids to move from multiple cards per row to two, then one, as the available width narrows.
