Mini-Redis 🗄️
A lightweight, in-memory key-value store built from scratch in Python — inspired by Redis. Supports strings, lists, sets, TTL expiry, and an interactive CLI.

PythonIn-MemoryRedis-inspiredMIT
✨ Features
String commands — SET, GET, DEL, EXISTS with optional TTL expiry
List commands — LPUSH, RPUSH, LPOP, RPOP, LRANGE
Set commands — SADD, SMEMBERS, SREM, SCARD, SISMEMBER
TTL / Expiry — lazy expiry on access + active cleanup
Interactive CLI — run commands directly from the terminal
Zero dependencies — pure Python standard library
📁 Project structure
Mini-redis/
├── mini_redis.py   # Core MiniRedis class — all data structures & commands
├── cli.py          # Interactive CLI to run commands in terminal
└── README.md
🚀 Getting started
# Clone the repo
git clone https://github.com/sakibraza07/Mini-redis.git
cd Mini-redis

# Run the CLI
python cli.py
No dependencies to install — just Python 3.x.

📖 Commands reference
Strings

Command	Description
SET key value [ex seconds]	Store a value, optional TTL in seconds
GET key	Retrieve a value
DEL key	Delete a key
EXISTS key	Check if a key exists (1 or 0)
Lists

Command	Description
LPUSH key value	Prepend value to list
RPUSH key value	Append value to list
LPOP key	Remove and return first element
RPOP key	Remove and return last element
LRANGE key start end	Get a range of elements
Sets

Command	Description
SADD key value [...]	Add members to a set
SMEMBERS key	Get all members of a set
SREM key value [...]	Remove members from a set
SCARD key	Count members in a set
SISMEMBER key value	Check if value is in set (1 or 0)
💡 Usage example
from mini_redis import MiniRedis

r = MiniRedis()

# Strings
r.set_key("name", "Sakib")
print(r.get_key("name"))        # Sakib

# TTL expiry
r.set_key("session", "abc123", ex=10)

# Lists
r.rpush("queue", "task1")
r.rpush("queue", "task2")
print(r.lrange("queue", 0, -1)) # ['task1', 'task2']

# Sets
r.sadd_key("tags", "python", "redis", "backend")
print(r.smembers_key("tags"))   # ['python', 'redis', 'backend']
🧠 What I learned
Building this project deepened my understanding of how in-memory databases handle data structures, lazy vs. active expiry strategies, and CLI design — all core concepts in backend and systems engineering.

Made with ❤️ by Sakib Raza · Open to SWE internship opportunities

## 🤝 Contributing

Contributions, ideas, and bug reports are welcome!

If you'd like to improve Mini-Redis:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test your changes.
5. Open a pull request with a clear description.

Feel free to suggest new Redis-inspired commands, performance improvements, or documentation updates.

## 📜 License

This project is licensed under the MIT License.
