右侧导航1
1
1
1

1
1
1
1
1

1
1
1
1
1
1
1
1

1
1
1
1
1
1



换岗* * * * * # -*- coding:utf-8 -*-

import re
import sys
import sqlalchemy
from conf import Engine_str
from DfToMysql import ToDataBase
from JsonToDF import ParseWorker
from crawl import Crawler
from log import RoughRunLog
from squeue import UrlQueue,DataFrameQueue
import time
import pandas as pd
import warnings
warnings.filterwarnings('ignore')

def remove_words(word):

    name = re.sub('深圳市', '', word)
    name = re.sub('（深圳）', '', name)
    name = re.sub('[（）]', '', name)
    name = re.sub('有限责任公司', '', name)
    name = re.sub('股份有限公司', '', name)
    name = re.sub('集团有限公司', '', name)
    name = re.sub('有限公司', '', name)
    name = re.sub('分公司', '', name)
    name = re.sub('子公司', '', name)
    name = re.sub('公司', '', name)
    name = re.sub('合伙人', '', name)
    name = re.sub('合伙企业', '', name)
    return name


def occur_period():
    time_ = time.strftime('%Y%m', time.localtime())
    if time_[-2:] == '01':
        occur_time = time.strftime('%Y', time.localtime()) + '12'
    else:
        occur_time = str(int(time.strftime('%Y%m', time.localtime())) - 1)
    return str(occur_time)


if  __name__ == '__main__':
    opt_args = sys.argv
    from optparse import OptionParser

    usage = "Usage: %prog [options] arg1 arg2 ..."
    parser = OptionParser(usage, version='%prog 1.0')
    parser.add_option('-s', '--user_span', default=7, action='store', type='int', dest="timespan",
                      help='the argv can be 0(all meg) ,1,3,7 or 10')
    (options, args) = parser.parse_args()
    user_span = options.timespan#默认7天内

    ROBJ = RoughRunLog()

    #======启动数据初步整理线程=============================
    for _ in range(5):
        Trans = ParseWorker(user_span)
        Trans.setDaemon(Trans)
        Trans.start()
    #=======  end ============================================
    #====== tomysql ================
    ToDB = ToDataBase()
    ToDB.setDaemon(True)
    ToDB.start()
    #======= end ===================
    #========= load data from mysql =================

    engine = sqlalchemy.create_engine(Engine_str)
    sqls = "select org_name,org_id from qhdata_warehouse.dw_org_base where occur_period='{0}';".format(occur_period())
    sqls = sqlalchemy.text(sqls)
    EntName_EntID = engine.execute(sqls).fetchall()
    df = pd.DataFrame(EntName_EntID, columns=['name', 'entid'])
    df = df.fillna("")
    df = df.drop_duplicates()
    df['name'] = df.name.apply(remove_words)
    for ind in df.index:
        name = df.loc[ind, "name"]
        entid = df.loc[ind, "entid"]
        UrlQueue.put((name, entid, 0))
    for _ in range(5):
        crawl = Crawler(user_span)
        crawl.setDaemon(True)
        crawl.start()
    UrlQueue.join()
    DataFrameQueue.join()
    time.sleep(4)
    ROBJ.end()