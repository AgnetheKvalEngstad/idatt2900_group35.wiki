## Frontend
Det ble brukt JSDoc til å dokumentere koden skrevet på frontend, og eksemplene under viser dokumentasjonen til React komponenter:

```TypeScript
/**
 * A React component that renders a "True or False" question variant.
 *
 * @param {TrueFalseVariantProps} props The props for the component.
 * @param {Array<{ question: string }>} props.questions An array of questions.
 * @param {function} props.handleButtonClick A function to handle button clicks.
 * @param {Object} props.selectedValues An object containing the current selected values for each question.
 * @param {Object} props.isCorrect An object indicating whether the answers are correct for each question.
 *
 * @returns The rendered "True or False" question variant component.
 */
export default function TrueFalseVariant({
  questions,
  handleButtonClick,
  selectedValues,
  isCorrect,
}: TrueFalseVariantProps) {
  // Resten av komponenten
}
```
```TypeScript
/**
 * A React component that renders a homepage that displays a grid of topic cards.
 * The topics are grouped by difficulty level, and each card
 * links to a corresponding topic page.
 *
 * @returns A React component that displays a loading state, error state,
 * or a grid of topic cards grouped by difficulty.
 */
export default function Homepage() {
  // Resten av komponenten
}
```

## Backend
I backend ble det brukt XML kommentarer for å dokumentere kildekoden. Nedenfor er eksempler fra dokumentasjon av en entitet.
```C#
namespace backend.models;

public class Bonus
{
    /// <summary>
    /// Entity that represents a bonus that can be earned by achieving a certain amount of points.
    /// </summary>
    public int Id { get; set; }
    public string Title { get; set; } = null!;
    public string Description { get; set; } = null!;
    public string Icon { get; set; } = null!;
    public int PointsNeeded { get; set; }
}
```