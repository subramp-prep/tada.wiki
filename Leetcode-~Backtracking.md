* [078-Subsets](https://github.com/subramp-prep/tada/wiki/Leetcode-~Backtracking#078--subsets)
* [090-Subsets II](https://github.com/subramp-prep/tada/wiki/Leetcode-~Backtracking#090-subsets-ii-contains-duplicates)
* [046-Permutations](https://github.com/subramp-prep/tada/wiki/Leetcode-~Backtracking#046-permutations)
* [047-Permutations II](https://github.com/subramp-prep/tada/wiki/Leetcode-~Backtracking#047-permutations-ii-contains-duplicates)
* [039-Combination Sum](https://github.com/subramp-prep/tada/wiki/Leetcode-~Backtracking#039-combination-sum)
* [040-Combination Sum II](https://github.com/subramp-prep/tada/wiki/Leetcode-~Backtracking#040-combination-sum-ii-contains-duplicate)
* [131-Palindrome Partitioning](https://github.com/subramp-prep/tada/wiki/Leetcode-~Backtracking#131-palindrome-partitioning)
* [017-Letter Combo](https://github.com/subramp-prep/tada/wiki/Leetcode-~Backtracking#017-letter-combinations-of-a-phone-number)
* [022-Generate Parantheses](https://github.com/subramp-prep/tada/wiki/Leetcode-~Backtracking#022-generate-parentheses)

## [078- Subsets](https://leetcode.com/problems/subsets/)

**Example**
```
Input: nums = [1,2,3]
Output:
[
  [3],
  [1],
  [2],
  [1,2,3],
  [1,3],
  [2,3],
  [1,2],
  []
]
```
```csharp
public List<List<Integer>> subsets(int[] nums) 
{
    IList<IList<int>> output = new List<IList<int>>();

    Array.Sort(nums);
    List<int> chosen = new List<int>();
    SubsetHelper(nums, chosen, output, 0);

    return output;
}

private static void SubsetHelper(int[] nums, List<int> chosen, IList<IList<int>> output, int start)
{
    output.Add(new List<int>(chosen));

    for (int i = start; i < nums.Length; i++)
    {
        chosen.Add(nums[i]);
        SubsetHelper(nums, chosen, output, i + 1);
        chosen.RemoveAt(chosen.Count - 1);
    }
}
```

## [090-Subsets II (contains duplicates)](https://leetcode.com/problems/subsets-ii/)

**Example**
```
Input: [1,2,2]
Output:
[
  [2],
  [1],
  [1,2,2],
  [2,2],
  [1,2],
  []
]
```

```csharp
public List<List<Integer>> subsetsWithDup(int[] nums) 
{
    IList<IList<int>> output = new List<IList<int>>();
    Array.Sort(nums);

    SubsetHelper(nums, new List<int>(), output, 0);

    return output;
}

private static void SubsetHelper(int[] nums, IList<int> chosen, IList<IList<int>> output, int start)
{
    output.Add(new List<int>(chosen));

    for (int i = start; i < nums.Length; i++)
    {
        if (i > start && nums[i] == nums[i-1])
        {
            continue;
        }

        chosen.Add(nums[i]);
        SubsetHelper(nums, chosen, output, i + 1);
        chosen.RemoveAt(chosen.Count - 1);
    }
}
```

## [046-Permutations](https://leetcode.com/problems/permutations/)

**Example**

```
Input: [1,2,3]
Output:
[
  [1,2,3],
  [1,3,2],
  [2,1,3],
  [2,3,1],
  [3,1,2],
  [3,2,1]
]
```

```csharp
public List<List<Integer>> permute(int[] nums) 
{
    IList<IList<int>> output = new List<IList<int>>();

    List<int> chosen = new List<int>();
    PermuteHelper(nums, chosen, output);
    return output;
}

private static void PermuteHelper(int[] input, List<int> chosen, IList<IList<int>> output)
{
    if (input.Length == chosen.Count)
    {
        output.Add(new List<int>(chosen));
    }
    else
    {
        for (int i = 0; i < input.Length; i++)
        {
            if (chosen.Contains(input[i]))
            {
                continue;
            }

            chosen.Add(input[i]);
            PermuteHelper(input, chosen, output);
            chosen.RemoveAt(chosen.Count - 1);
        }
    }
}
```

## [047-Permutations II (contains duplicates)](https://leetcode.com/problems/permutations-ii/)

**Example**
```
Input: [1,1,2]
Output:
[
  [1,1,2],
  [1,2,1],
  [2,1,1]
]
```

```csharp
public List<List<Integer>> permuteUnique(int[] nums) 
{
    IList<IList<int>> output = new List<IList<int>>();
    Array.Sort(nums);

    PermutationHelper(nums, new List<int>(), output, new bool[nums.Length]);

    return output;
}

private static void PermutationHelper(int[] nums, IList<int> chosen, 
                                      IList<IList<int>> output,
                                      bool[] used)
{
    if (chosen.Count == nums.Length)
    {
        output.Add(new List<int>(chosen));
    }
    else
    {
        for (int i = 0; i < nums.Length; i++)
        {
            if (used[i] || i > 0 && nums[i] == nums[i-1] && !used[i-1])
            {
                continue;
            }

            used[i] = true;
            chosen.Add(nums[i]);

            PermutationHelper(nums, chosen, output, used);

            used[i] = false;
            chosen.RemoveAt(chosen.Count - 1);
        }
    }
}
```

## [039-Combination Sum](https://leetcode.com/problems/combination-sum/)

**Example 1:**
```
Input: candidates = [2,3,6,7], target = 7,
A solution set is:
[
  [7],
  [2,2,3]
]
```

**Example 2:**
```
Input: candidates = [2,3,5], target = 8,
A solution set is:
[
  [2,2,2,2],
  [2,3,3],
  [3,5]
]
```

```csharp
public List<List<Integer>> combinationSum(int[] nums, int target) 
{
    IList<IList<int>> output = new List<IList<int>>();

    if (candidates.Length > 0 && target > 0)
    {
        //List<int> source = new List<int>(candidates);
        Array.Sort(candidates);

        CombinationSumHelperI(output, new List<int>(), candidates, target, 0);
    }

    return output;
}

private static void CombinationSumHelperI(IList<IList<int>> output, 
                                          IList<int> chosen, 
                                          int[] nums, int remain, int start)
{
    if (remain < 0)
    {
        return;
    }
    else if(remain == 0)
    {
        output.Add( new List<int>(chosen));
    }
    else
    {
        for (int i = start; i < nums.Length; i++)
        {
            chosen.Add(nums[i]);
            CombinationSumHelperI(output, chosen, nums, remain - nums[i], i);
            chosen.RemoveAt(chosen.Count - 1);
        }
    }
}
```

## [040-Combination Sum II (contains duplicate)](https://leetcode.com/problems/combination-sum-ii/)

**Example 1**
```
Input: candidates = [10,1,2,7,6,1,5], target = 8,
A solution set is:
[
  [1, 7],
  [1, 2, 5],
  [2, 6],
  [1, 1, 6]
]
```

**Example 2**
```
Input: candidates = [2,5,2,1,2], target = 5,
A solution set is:
[
  [1,2,2],
  [5]
]
```

```csharp
public List<List<Integer>> combinationSum2(int[] nums, int target) 
{
    List<List<Integer>> list = new ArrayList<>();
    Arrays.sort(nums);
    backtrack(list, new ArrayList<>(), nums, target, 0);
    return list;
    
}

private void backtrack(List<List<Integer>> list, List<Integer> tempList, int [] nums, int remain, int start)
{
    if(remain < 0) return;
    else if(remain == 0) list.add(new ArrayList<>(tempList));
    else{
        for(int i = start; i < nums.length; i++){
            if(i > start && nums[i] == nums[i-1]) continue; // skip duplicates
            tempList.add(nums[i]);
            backtrack(list, tempList, nums, remain - nums[i], i + 1);
            tempList.remove(tempList.size() - 1); 
        }
    }
} 
```

## [131-Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/)

**Example**
```
Input: "aab"
Output:
[
  ["aa","b"],
  ["a","a","b"]
]
```
```csharp
public List<List<String>> partition(String s) 
{
    IList<IList<string>> output = new List<IList<string>>();

    List<string> path = new List<string>();
    dfs(0, s, path, output);

    return output;
}

private static void dfs(int index, string s, List<string> path, IList<IList<string>> output)
{
    if (index == s.Length)
    {
        output.Add(path.ToArray());
    }
    else
    {
        for (int i = index; i < s.Length; i++)
        {
            if (IsPalindrome(s, index, i))
            {
                path.Add(s.Substring(index, i - index + 1));
                dfs(i+1, s, path, output);
                path.RemoveAt(path.Count-1);
            }
        }
    }
}

private static bool IsPalindrome(string s, int low, int high)
{
    while (low < high)
    {
        if (s[low++] != s[high--])
        {
            return false;
        }
    }

    return true;
}
```

## [017-Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/description/)

**Example**
```
Input: "23"
Output: ["ad", "ae", "af", "bd", "be", "bf", "cd", "ce", "cf"].
```

```csharp
private static string[] keyboard = {
    "",     //0
    "",     //1 
    "abc",  //2
    "def",  //3 
    "ghi",  //4
    "jkl",  //5
    "mno",  //6
    "pqrs", //7
    "tuv",  //8
    "wxyz"  //9
};

public static IList<string> LetterCombinations(string digits)
{
    IList<string> combinations = new List<string>();

    var builder = new StringBuilder();
    Perform(digits, 0, builder, combinations);

    return combinations;
}

private static void Perform(string input, int scanIndex, StringBuilder chosen, IList<string> combinations)
{
    if (chosen.Length == input.Length)
    {
        if (chosen.Length > 0)
            combinations.Add(chosen.ToString());
    }
    else
    {
        var keyboardIndex = input[scanIndex] - '0';
        var letters = keyboard[keyboardIndex];

        // choose -> explore -> unchoose
        for (int index = 0; index < letters.Length; index++)
        {
            char c = letters[index];
            chosen.Append(c);

            Perform(input, scanIndex + 1, chosen, combinations);

            chosen.Remove(chosen.Length - 1, 1);
        }
    }
}
```

## [022-Generate Parentheses](https://leetcode.com/problems/generate-parentheses/description/)

**Example**
```
[
  "((()))",
  "(()())",
  "(())()",
  "()(())",
  "()()()"
]
```

```csharp
public static void backtrack(HashSet<string> ans, string cur, int open, int close, int max)
{
    if (cur.Length == max * 2)
    {
        ans.Add(cur);
    }
    else
    {
        if (open < max)
            backtrack(ans, cur + "(", open + 1, close, max);

        if (close < open)
            backtrack(ans, cur + ")", open, close + 1, max);
    }
}
```