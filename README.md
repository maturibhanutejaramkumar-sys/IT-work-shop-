import urllib.request
import json

def get_repo_info(owner: str, repo: str):
    url = f"https://api.github.com/repos/{owner}/{repo}"
    req = urllib.request.Request(url, headers={"User-Agent": "Python-GitHub-Fetcher"})

    try:
        with urllib.request.urlopen(req) as response:
            data = json.loads(response.read().decode())
            print(f"Repository : {data['full_name']}")
            print(f"Description: {data.get('description', 'No description')}")
            print(f"Language   : {data.get('language', 'N/A')}")
            print(f"Stars      : {data['stargazers_count']:,}")
            print(f"Forks      : {data['forks_count']:,}")
            print(f"URL        : {data['html_url']}")
    except Exception as e:
        print(f"Error fetching repository: {e}")

if __name__ == "__main__":
    # Example: Fetch info for torvalds/linux
    get_repo_info("torvalds", "linux")


