<template>
    <Breadcrumb :home="home" :model="items" />

    <form @submit.prevent="srhList" class="space-y-4">
        <fieldset :disabled="loading" :inert="loading" class="search-fieldset">
        <Toolbar class="flex flex-wrap mt-2 mb-2 gap-1 w-full">
            <template #start>
                <div class="flex flex-wrap items-center gap-2 w-full">
                    <DateRangePicker
                        v-model:startDate="form.strDate"
                        v-model:endDate="form.endDate"
                        @change="handleDateChange"
                    />

                    <FloatLabel variant="on">
                        <Select
                            v-model="form.procCd"
                            :options="procCds"
                            optionLabel="codeNm"
                            optionValue="code"
                            style="width: 120px"
                        />
                        <label for="on_label">관리구분</label>
                    </FloatLabel>

                    <Button
                        label="검색"
                        :loading="loading && loadingMessage === '조회 중입니다...'"
                        :disabled="loading"
                        icon="pi pi-search"
                        type="submit"
                        class="bg-blue-500 text-white hover:bg-blue-600"
                    />
                </div>
            </template>
        </Toolbar>
        </fieldset>
    </form>

    <div class="flex items-center justify-end gap-2 mb-2">
        <Button label="엑셀" icon="pi pi-file-excel" severity="success" :disabled="loading" @click="downloadExcel" />
    </div>

    <div class="table-loading-container" :aria-busy="loading">
        <div v-if="loading" class="loading-overlay" role="status">
            <i class="pi pi-spin pi-spinner loading-spinner" aria-hidden="true"></i>
            <span>{{ loadingMessage }}</span>
        </div>
    <div class="table-wrap" :inert="loading">
        <table class="item-use-table">
            <thead>
                <tr>
                    <th style="width:110px;">칭량일자</th>
                    <th style="width:130px;">제조번호</th>
                    <th style="width:110px;">품목코드</th>
                    <th style="width:350px;">품목명</th>
                    <th style="width:90px;">생산량</th>
                    <th style="width:60px;">단위</th>
                    <th style="width:110px;">품목코드</th>
                    <th style="width:350px;">품목명</th>
                    <th style="width:100px;">규격</th>
                    <th style="width:100px;">소요량</th>
                </tr>
            </thead>

            <tbody>
                <tr v-if="mergedRows.length === 0">
                    <td colspan="10" class="empty-cell">조회된 데이터가 없습니다.</td>
                </tr>

                <tr v-for="(row, index) in mergedRows" :key="index">
                    <td v-if="row._showMerge" :rowspan="row._rowspan" class="text-center">
                        {{ row.prodDate }}
                    </td>

                    <td v-if="row._showMerge" :rowspan="row._rowspan" class="text-center">
                        {{ row.makeNo }}
                    </td>

                    <td v-if="row._showMerge" :rowspan="row._rowspan" class="text-center">
                        {{ row.itemCd }}
                    </td>

                    <td v-if="row._showMerge" :rowspan="row._rowspan">
                        <span class="break-words">{{ row.itemName }}</span>
                    </td>

                    <td v-if="row._showMerge" :rowspan="row._rowspan" class="text-right">
                        {{ formatNumber(row.orderQty) }}
                    </td>

                    <td v-if="row._showMerge" :rowspan="row._rowspan" class="text-center">
                        {{ row.unit }}
                    </td>

                    <td class="text-center">{{ row.bomItemCd }}</td>
                    <td>{{ row.bomItemName }}</td>
                    <td class="text-center">{{ row.spec }}</td>
                    <td class="text-right">{{ formatNumber(row.qty) }}</td>
                </tr>
            </tbody>
        </table>
    </div>
    </div>
</template>

<script setup>
import { ApiStock } from '@/api/apiStock';
import DateRangePicker from '@/components/DateRangePicker.vue';
import { formatNumber, minMonth, todayKST } from '@/util/common';
import { handleApiError } from "@/util/errorHandler";
import ExcelJS from 'exceljs';
import { computed, nextTick, onMounted, reactive, ref } from 'vue';

const loading = ref(false);
const loadingMessage = ref('조회 중입니다...');

const waitForPaint = async () => {
    await nextTick();
    await new Promise(resolve => {
        requestAnimationFrame(() => requestAnimationFrame(resolve));
    });
};
const form = reactive({
    strDate: minMonth(todayKST(), 3),
    endDate: todayKST(),
    procCd: 'ALL',
    itemGrp1: '',
    itemTypeCd: '',
    areaCd: '',
    itemName: '',
    itemCd: '',
    stdDate: todayKST(),
});

const itemUseList = ref([]);

const procCds = ref([
    { code: 'ALL', codeNm: '전체' },
    { code: 'PRC001', codeNm: '칭량/제조' },
    { code: 'PRC003', codeNm: '코팅' },
    { code: 'PRC004', codeNm: '충전' },
    { code: 'PRC005', codeNm: '포장' }
]);

const mergeFields = ['prodDate', 'makeNo', 'itemCd', 'itemName', 'orderQty', 'unit'];

const getMergeKey = (row) => {
    return mergeFields.map((field) => row[field] ?? '').join('|');
};

const mergedRows = computed(() => {
    const list = itemUseList.value ?? [];

    return list.map((row, index, arr) => {
        const currentKey = getMergeKey(row);
        const prevKey = index > 0 ? getMergeKey(arr[index - 1]) : null;

        const isFirst = currentKey !== prevKey;

        let rowspan = 1;

        if (isFirst) {
            for (let i = index + 1; i < arr.length; i++) {
                if (getMergeKey(arr[i]) === currentKey) {
                    rowspan++;
                } else {
                    break;
                }
            }
        }

        return {
            ...row,
            _showMerge: isFirst,
            _rowspan: rowspan
        };
    });
});

const handleDateChange = () => {};

const srhList = async () => {
    if (loading.value) return;
    loadingMessage.value = '조회 중입니다...';
    loading.value = true;

    try {
        await waitForPaint();
        const params = { ...form };
        const data = await ApiStock.getItemUseList(params);

        itemUseList.value = data.sort((a, b) => {
            return getMergeKey(a).localeCompare(getMergeKey(b));
        });
        await waitForPaint();
    } catch (error) {
        handleApiError(error);
    } finally {
        loading.value = false;
    }
};

onMounted(async () => {});

const home = ref({
    icon: 'pi pi-home'
});

const items = ref([
    { label: '재고관리' },
    { label: '품목별사용량' },
    { label: '품목별사용량 목록' },
]);

const downloadExcel = async () => {
    if (loading.value) return;
    loadingMessage.value = '엑셀 생성 중입니다...';
    loading.value = true;
    try {
        await waitForPaint();
        await createExcelFile();
    } catch (error) {
        handleApiError(error);
    } finally {
        loading.value = false;
    }
};

const createExcelFile = async () => {
    const rows = mergedRows.value;

    const workbook = new ExcelJS.Workbook();

    const worksheet = workbook.addWorksheet('품목별사용량');

    // 컬럼 설정
    worksheet.columns = [
        { header: '칭량일자', key: 'prodDate', width: 15 },
        { header: '제조번호', key: 'makeNo', width: 25 },
        { header: '품목코드', key: 'itemCd', width: 18 },
        { header: '품목명', key: 'itemName', width: 65 },
        { header: '생산량', key: 'orderQty', width: 15 },
        { header: '단위', key: 'unit', width: 10 },
        { header: '품목코드', key: 'bomItemCd', width: 18 },
        { header: '품목명', key: 'bomItemName', width: 55 },
        { header: '규격', key: 'spec', width: 20 },
        { header: '소요량', key: 'qty', width: 15 }
    ];

    const toNumber = (value) => {
        if (value == null || value === '') return null;

        const num = Number(
            String(value).replace(/,/g, '')
        );

        return Number.isFinite(num) ? num : value;
    };

    // 데이터 등록
    rows.forEach(row => {
        worksheet.addRow({
            prodDate: row._showMerge ? row.prodDate : null,
            makeNo: row._showMerge ? row.makeNo : null,
            itemCd: row._showMerge ? row.itemCd : null,
            itemName: row._showMerge ? row.itemName : null,
            orderQty: row._showMerge ? toNumber(row.orderQty) : null,
            unit: row._showMerge ? row.unit : null,

            bomItemCd: row.bomItemCd,
            bomItemName: row.bomItemName,
            spec: row.spec,
            qty: toNumber(row.qty)
        });
    });

    // 공통 테두리
    const border = {
        top: {
            style: 'thin',
            color: { argb: 'FFD9D9D9' }
        },
        bottom: {
            style: 'thin',
            color: { argb: 'FFD9D9D9' }
        },
        left: {
            style: 'thin',
            color: { argb: 'FFD9D9D9' }
        },
        right: {
            style: 'thin',
            color: { argb: 'FFD9D9D9' }
        }
    };

    // 헤더 스타일
    const headerRow = worksheet.getRow(1);

    headerRow.height = 28;

    headerRow.eachCell(cell => {
        cell.font = {
            name: '맑은 고딕',
            size: 10,
            bold: true,
            color: { argb: 'FFFFFFFF' }
        };

        cell.fill = {
            type: 'pattern',
            pattern: 'solid',
            fgColor: { argb: 'FFBCAAA4' }
        };

        cell.alignment = {
            horizontal: 'center',
            vertical: 'middle'
        };

        cell.border = border;
    });

    // 셀 병합 (A ~ F)
    rows.forEach((row, index) => {
        if (!row._showMerge || row._rowspan <= 1) {
            return;
        }

        const startRow = index + 2;
        const endRow = startRow + row._rowspan - 1;

        for (let col = 1; col <= 6; col++) {
            worksheet.mergeCells(
                startRow,
                col,
                endRow,
                col
            );
        }
    });

    // 데이터 스타일
    for (let r = 2; r <= worksheet.rowCount; r++) {

        const excelRow = worksheet.getRow(r);

        excelRow.height = 24;

        for (let c = 1; c <= 10; c++) {

            const cell = excelRow.getCell(c);

            cell.font = {
                name: '맑은 고딕',
                size: 10,
                color: { argb: 'FF001F4D' }
            };

            cell.border = border;

            let horizontal = 'center';

            // 품목명 왼쪽 정렬
            if ([4, 8].includes(c)) {
                horizontal = 'left';
            }

            // 생산량, 소요량 오른쪽 정렬
            if ([5, 10].includes(c)) {
                horizontal = 'right';
            }

            cell.alignment = {
                horizontal: horizontal,
                vertical: 'middle',
                wrapText: [4, 8].includes(c)
            };

            // 숫자 형식
            if ([5, 10].includes(c)) {

                const value = cell.value;

                if (typeof value === 'number') {
                    cell.numFmt = Number.isInteger(value)
                        ? '#,##0'
                        : '#,##0.######';
                }
            }
        }
    }

    // 엑셀 파일 생성
    const buffer = await workbook.xlsx.writeBuffer();

    const blob = new Blob(
        [buffer],
        {
            type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'
        }
    );

    const url = window.URL.createObjectURL(blob);

    const link = document.createElement('a');

    link.href = url;
    link.download = '품목별사용량 리스트.xlsx';

    document.body.appendChild(link);

    link.click();

    document.body.removeChild(link);

    setTimeout(() => {
        window.URL.revokeObjectURL(url);
    }, 1000);
};
</script>

<style scoped>
.search-fieldset {
    border: 0;
    padding: 0;
    margin: 0;
    min-width: 0;
}
.table-loading-container {
    position: relative;
    min-height: 150px;
}
.loading-overlay {
    position: absolute;
    inset: 0;
    z-index: 10;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 12px;
    background: rgba(255, 255, 255, 0.75);
    color: #334155;
    font-size: 15px;
    font-weight: 600;
}
.loading-spinner {
    font-size: 36px;
    color: #2563eb;
}

.table-wrap {
    width: 100%;
    max-height: 700px;
    overflow: auto;
}

.item-use-table {
    width: 100%;
    table-layout: fixed;
    border-collapse: collapse;
    font-size: 14px;
    color: #001f4d;
}

.item-use-table th {
    position: sticky;
    top: 0;
    z-index: 2;
    background-color: #BCAAA4;
    color: white;
    text-align: center;
    font-family: monaco, Consolas;
    height: 38px;
    border: 1px solid #dfe7ef;
}

.item-use-table td {
    height: 38px;
    padding: 0.5rem 0.75rem;
    border: 1px solid #dfe7ef;
    vertical-align: middle;
    background-color: white;
}

.text-center {
    text-align: center;
}

.text-right {
    text-align: right;
}

.empty-cell {
    text-align: center;
    height: 80px;
    color: #777;
}

.break-words {
    word-break: break-word;
}
</style>
