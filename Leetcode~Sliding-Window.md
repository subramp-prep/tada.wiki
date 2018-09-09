* [079-Minimum Window Substring](https://github.com/subramp-prep/tada/wiki/Leetcode~Sliding-Window/#079-minimum-window-substring)
* [003-Longest Substring Without Repeating Characters](https://github.com/subramp-prep/tada/wiki/Leetcode~Sliding-Window/#003-longest-substring-without-repeating-characters)
* [030-Substring with Concatenation of All Words](https://github.com/subramp-prep/tada/wiki/Leetcode~Sliding-Window/#030-substring-with-concatenation-of-all-words)
* [438-Find All Anagrams in a String](https://github.com/subramp-prep/tada/wiki/Leetcode~Sliding-Window/#438-find-all-anagrams-in-a-string)
* [567-Permutations in a String](https://github.com/subramp-prep/tada/wiki/Leetcode~Sliding-Window/#438-find-all-anagrams-in-a-string)


## [079-Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/description/)

**Example:**
```
Input: S = "ADOBECODEBANC", T = "ABC"
Output: "BANC"
```

```csharp
public static string MinWindow(string s, string t)
{
    if (t.Length > s.Length) 
        return "";

    Dictionary<char, int> map = new Dictionary<char, int>();

    foreach (char c in t.ToCharArray())
    {
        if (map.GetValueOrDefault(c, 0) == 0)
        {
            map.Add(c, 1);
        }
        else
        {
            map[c] += 1;
        }
    }
    int counter = map.Count;

    int begin = 0, end = 0;
    int head = 0;
    int len = int.MaxValue;

    while (end < s.Length)
    {
        char c = s[end];
        if (map.ContainsKey(c))
        {
            map[c] -= 1;
            if (map[c] == 0)
            {
                counter--;
            }
        }
        end++;

        while (counter == 0)
        {
            char tempc = s[begin];
            if (map.ContainsKey(tempc))
            {
                map[tempc] += 1;
                if (map[tempc] > 0)
                {
                    counter++;
                }
            }
            if (end - begin < len)
            {
                len = end - begin;
                head = begin;
            }
            begin++;
        }

    }
    if (len == int.MaxValue) return "";
    return s.Substring(head, len);
}
```

## [003-Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/description/)

**Example 1:**
```
Input: "abcabcbb"
Output: 3 
Explanation: The answer is "abc", which the length is 3.
```

**Example 2:**
```
Input: "bbbbb"
Output: 1
Explanation: The answer is "b", with the length of 1.
```

**Example 3:**
```
Input: "pwwkew"
Output: 3
Explanation: The answer is "wke", with the length of 3. 
             Note that the answer must be a substring, "pwke" is a subsequence and not a substring.
```

## [030-Substring with Concatenation of All Words](https://leetcode.com/problems/substring-with-concatenation-of-all-words/description/)

**Example 1:**
```
Input:
  s = "barfoothefoobarman",
  words = ["foo","bar"]
Output: [0,9]
Explanation: Substrings starting at index 0 and 9 are "barfoor" and "foobar" respectively.
The output order does not matter, returning [9,0] is fine too.
```

**Example 2:**
```
Input:
  s = "wordgoodstudentgoodword",
  words = ["word","student"]
Output: []
```

## [438-Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/description/)

**Example 1:**
```
Input:
s: "cbaebabacd" p: "abc"

Output:
[0, 6]

Explanation:
The substring with start index = 0 is "cba", which is an anagram of "abc".
The substring with start index = 6 is "bac", which is an anagram of "abc".
```

**Example 2:**
```
Input:
s: "abab" p: "ab"

Output:
[0, 1, 2]

Explanation:
The substring with start index = 0 is "ab", which is an anagram of "ab".
The substring with start index = 1 is "ba", which is an anagram of "ab".
The substring with start index = 2 is "ab", which is an anagram of "ab".
```

```csharp
public static IList<int> FindAnagrams(string s, string p)
{
    IList<int> indices = new List<int>();

    Dictionary<char, int> map = new Dictionary<char, int>();

    foreach (char c in p.ToCharArray())
    {
        if (map.GetValueOrDefault(c, 0) == 0)
        {
            map.Add(c, 1);
        }
        else
        {
            map[c] += 1;
        }
    }
    int counter = map.Count;

    int begin = 0, end = 0;
    while (end < s.Length)
    {
        char c = s[end];
        if (map.ContainsKey(c))
        {
            map[c] -= 1;
            if (map[c] == 0)
            {
                counter--;
            }
        }
        end++;

        while (counter == 0)
        {
            char tempc = s[begin];
            if (map.ContainsKey(tempc))
            {
                map[tempc] += 1;
                if (map[tempc] > 0)
                {
                    counter++;
                }
            }

            //if (end - begin < len)
            if(end - begin == p.Length)
            {
                indices.Add(begin);
            }
            begin++;
        }

    }

    return indices;
}
```

## [567-Permutations in String](https://leetcode.com/problems/permutation-in-string/description/)

**Example 1:**
```
Input:s1 = "ab" s2 = "eidbaooo"
Output:True
Explanation: s2 contains one permutation of s1 ("ba").
```

**Example 2:**
```
Input:s1= "ab" s2 = "eidboaoo"
Output: False
```

```csharp
public static bool CheckInclusion(string s1, string s2)
{
    if (s1.Length > s2.Length)
        return false;

    Dictionary<char, int> map = new Dictionary<char, int>();
    foreach (char c in s1.ToCharArray())
    {
        if (map.GetValueOrDefault(c, 0) == 0)
        {
            map.Add(c, 1);
        }
        else
        {
            map[c] += 1;
        }
    }
    int counter = map.Count;
    int begin = 0, end = 0;

    while (end < s2.Length)
    {
        char c = s2[end];
        if (map.ContainsKey(c))
        {
            map[c] -= 1;
            if (map[c] == 0)
            {
                counter--;
            }
        }

        end++;

        while (counter == 0)
        {
            char tempc = s2[begin];
            if (map.ContainsKey(tempc))
            {
                map[tempc] += 1;
                if (map[tempc] > 0)
                {
                    counter++;
                }
            }
            if (end - begin == s1.Length)
            {
                return true;
            }
            begin++;
        }

    }
    return false;
}
```