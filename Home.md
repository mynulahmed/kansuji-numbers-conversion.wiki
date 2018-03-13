Welcome to the kansuji-numbers-conversion wiki!

Converts kansuji (kanji numbers) to Arabic numbers in C#.
C#にて漢数字から数字に変換を行います。

Example (例）
三百万五千 -> 3005000

/// <summary>
        /// converts kansuji into numbers
        /// ex. 三百万五千 -> 3005000
        /// </summary>
        /// <param name="kansuji"></param>
        /// <returns></returns>
        public static long kansujiToNumbers(string kansuji)
        {
            char[] singlekansuji = new char[] { '〇', '一', '二', '三', '四', '五', '六', '七', '八', '九' };
            int[] singleNumbers = new int[] { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
            char[] kansujiScales = new char[] { '十', '百', '千', '万', '億', '兆', '京' };
            long[] numberScales = new long[] { 10, 100, 1000, 10000, 100000000, 1000000000000, 10000000000000000 };
            long tempNumber = 0;
            int pos = 0;

            while (pos < kansuji.Length)
            {
                if (kansujiScales.Contains(kansuji[pos]))
                {
                    tempNumber = (tempNumber < 1 ? 1 : tempNumber) *
                        numberScales[Array.IndexOf(kansujiScales, kansuji[pos])];
                    pos++;
                }
                else if (singlekansuji.Contains(kansuji[pos]))
                {
                    if (pos < kansuji.Length - 1 && kansujiScales.Contains(kansuji[pos + 1]))
                    {
                        tempNumber = tempNumber +
                            singleNumbers[Array.IndexOf(singlekansuji, kansuji[pos])] *
                            numberScales[Array.IndexOf(kansujiScales, kansuji[pos + 1])];
                    }
                    else
                    {
                        tempNumber = tempNumber + singleNumbers[Array.IndexOf(singlekansuji, kansuji[pos])];
                    }
                    pos += 2;
                }
            }
            return tempNumber;
        }