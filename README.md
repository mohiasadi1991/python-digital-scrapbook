import json
from pathlib import Path
from datetime import datetime

DATA_FILE = Path("scrapbook.json")


def load_entries():
  if not DATA_FILE.exists():
      return []

  try:
      data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
      return data if isinstance(data, list) else []
  except (OSError, json.JSONDecodeError):
      print("Could not read scrapbook data.")
      return []


def save_entries(entries):
  DATA_FILE.write_text(
      json.dumps(entries, indent=4, ensure_ascii=False),
      encoding="utf-8"
  )


def add_entry(entries):
  print("\n=== Add New Entry ===")

  title = input("Title: ").strip()
  if not title:
      print("Title cannot be empty.")
      return

  content = input("Write your note: ").strip()
  if not content:
      print("Content cannot be empty.")
      return

  category = input("Category: ").strip() or "General"
  tags = input("Tags (comma separated): ").strip()

  entry = {
      "id": max(
          (item.get("id", 0) for item in entries
           if isinstance(item.get("id"), int)),
          default=0
      ) + 1,
      "title": title,
      "content": content,
      "category": category,
      "tags": [tag.strip() for tag in tags.split(",") if tag.strip()],
      "created_at": datetime.now().strftime("%Y-%m-%d %H:%M")
  }

  entries.append(entry)
  save_entries(entries)
  print("Entry saved successfully!")


def show_entries(entries):
  if not entries:
      print("\nYour scrapbook is empty.")
      return

  print("\n=== Your Scrapbook ===")

  for entry in entries:
      print(f"\nID: {entry['id']} | {entry['title']}")
      print(f"Category: {entry['category']}")
      print(f"Tags: {', '.join(entry['tags']) or 'None'}")
      print(f"Created: {entry['created_at']}")
      print(f"Content: {entry['content']}")
      print("-" * 45)


def search_entries(entries):
  keyword = input("Enter search keyword: ").strip().lower()

  if not keyword:
      print("Search keyword cannot be empty.")
      return

  results = []

  for entry in entries:
      searchable = " ".join([
          entry["title"],
          entry["content"],
          entry["category"],
          " ".join(entry["tags"])
      ]).lower()

      if keyword in searchable:
          results.append(entry)

  print(f"\nFound {len(results)} matching entries.")
  show_entries(results)


def delete_entry(entries):
  show_entries(entries)

  if not entries:
      return

  try:
      entry_id = int(input("\nEnter ID to delete: "))
  except ValueError:
      print("Please enter a valid number.")
      return

  updated = [entry for entry in entries if entry["id"] != entry_id]

  if len(updated) == len(entries):
      print("Entry not found.")
      return

  entries[:] = updated
  save_entries(entries)
  print("Entry deleted successfully!")


def show_statistics(entries):
  categories = {}

  for entry in entries:
      category = entry["category"]
      categories[category] = categories.get(category, 0) + 1

  print("\n=== Scrapbook Statistics ===")
  print(f"Total entries: {len(entries)}")

  if categories:
      print("\nEntries by category:")
      for category, count in sorted(categories.items()):
          print(f"{category}: {count}")


def main():
  entries = load_entries()

  while True:
      print("\n=== Digital Scrapbook ===")
      print("1. Add entry")
      print("2. View all entries")
      print("3. Search entries")
      print("4. Delete entry")
      print("5. View statistics")
      print("6. Exit")

      choice = input("\nChoose an option: ").strip()

      if choice == "1":
          add_entry(entries)
      elif choice == "2":
          show_entries(entries)
      elif choice == "3":
          search_entries(entries)
      elif choice == "4":
          delete_entry(entries)
      elif choice == "5":
          show_statistics(entries)
      elif choice == "6":
          print("Goodbye!")
          break
      else:
          print("Invalid choice. Try again.")


if __name__ == "__main__":
  main()
