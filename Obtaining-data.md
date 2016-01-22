1. for i in {2..949}; do wget www.hse.ru/news/page$i.html; done
2. hse_ru_parse.py (@get_links)
3. while read line; do wget $line; done < all_links.txt
4. hse_ru_parse.py (@get_text)

PROFIT!