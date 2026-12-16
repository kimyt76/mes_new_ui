<template>

<Breadcrumb :home="home" :model="items"/>
<form @submit.prevent="srhList" class="space-y-4">
    <Toolbar class="flex flex-wrap mt-2 mb-2 gap-1 w-full"  >
        <template #start>
            <div class="flex flex-wrap items-center gap-2 w-full">
                <DateRangePicker
                    v-model:startDate="form.strDate"
                    v-model:endDate="form.endDate"
                    @change="handleDateChange"
                />
                <FloatLabel variant="on">
                    <Select v-model="form.itemTypeCd" :options="itemTypeCds"
                        optionLabel="codeNm"
                        optionValue="code"
                        style="width: 120px"
                        @change="srhList"
                        />
                    <label for="on_label">품목구분</label>
                </FloatLabel>
                <FloatLabel variant="on">
                    <InputText id="on_label1" v-model="form.testNo" style="width: 150px" />
                    <label for="on_label1">시험번호</label>
                </FloatLabel>
                <FloatLabel variant="on">
                    <InputText id="on_label1" v-model="form.customerName" style="width: 150px" />
                    <label for="on_label1">업체명</label>
                </FloatLabel>
                <FloatLabel variant="on">
                    <InputText id="on_label" v-model="form.itemName" style="width: 180px"/>
                    <label for="on_label">품목명</label>
                </FloatLabel>
                <FloatLabel variant="on">
                    <InputText id="on_label1" v-model="form.itemCd" style="width: 150px"/>
                    <label for="on_label1">상세분류</label>
                </FloatLabel>
                <FloatLabel variant="on">
                    <Select v-model="form.defectGbs" :options="defectGbs"
                        optionLabel="codeNm"
                        optionValue="code"
                        style="width: 120px"
                        @change="srhList"
                        />
                    <label for="on_label">불량구분</label>
                </FloatLabel>
                 <FloatLabel variant="on">
                    <Select v-model="form.defectTypeCd" :options="defectTypeCds"
                        optionLabel="codeNm"
                        optionValue="code"
                        style="width: 120px"
                        @change="srhList"
                        />
                    <label for="on_label">불량유형</label>
                </FloatLabel>
                <Button label="검색" icon="pi pi-search" type="submit" class="bg-blue-500 text-white hover:bg-blue-600" />
                <Button label="초기화" icon="pi pi-refresh" severity="secondary" type="button" @click="resetSearch" />
            </div>
        </template>
    </Toolbar>
</form>

<div class="flex items-center justify-end gap-2 mb-2">
    <Button label="불량등록" class="p-button-contrast" @click="selectRowClick('')"></Button>
    <Button label="일일품질이슈(Excel)" icon="pi pi-file-excel" severity="success" @click="downloadExcel('D')"></Button>
</div>

<div>
    <DataTable
        v-model:selection="selectItem"
        :value="qcDefectDetailList"
        dataKey="qcTestId"
        paginator :rows="20"
        :rowsPerPageOptions="[20,30,40]"
        scrollable
        scrollHeight="700px"
        showGridlines
        class="my-table excel-copy-table"
        >

        <Column selectionMode="single"  headerStyle="width: 3rem" style="text-align: center;"></Column>
        <Column field="testNo"          header="시험번호"  :style="{ width: '120px', textAlign: 'center' }"  >
            <template #body="slotProps">
                <div @click="selectRowClick(slotProps.data)" class="clickable-cell">
                    {{ slotProps.data.testNo }}
                </div>
            </template>
        </Column>
        <Column field="occurDate"       header="발생일자"  :style="{ width: '110px', textAlign: 'center'}"   />
        <Column field="customerName"    header="업체명"    :style="{ width: '220px', textAlign: 'center'}" />
        <Column field="itemName"        header="품목명"    :style="{ width: '380px'}"/>
        <Column field="itemTypeCd"      header="품목구분"  :style="{ width: '90px', textAlign: 'center'}" />
        <Column field="detailType"      header="상세분류"  :style="{ width: '160px', textAlign: 'center'}" />
        <Column field="defectTypeCd"    header="불량유형"  :style="{ width: '90px', textAlign: 'center'}" />
        <Column field="defectGb"        header="불량구분"  :style="{ width: '90px', textAlign: 'center'}" />
    </DataTable>
</div>

</template>


<script setup>
import { ApiCommon } from '@/api/apiCommon';
import { ApiQc } from '@/api/apiQc';
import DateRangePicker from '@/components/DateRangePicker.vue';
import { useAlertStore } from '@/stores/alert';
import { addMonth, isEmpty, minMonth, todayKST } from '@/util/common';
import { handleApiError } from '@/util/errorHandler';
import { useDialog } from 'primevue';
import { computed, onMounted, reactive, ref } from 'vue';
import QcDefectDetailReg from './QcDefectDetailReg.vue';

const {vInfo, vWarning} = useAlertStore()
const dialog = useDialog()
const loading = ref(false);
const selectItem = ref(null);
const qcDefectDetailList = ref([]);
const itemTypeCds = ref([]);
const defectGbs = ref([]);
const allDefectTypeList = ref([]);

const form = reactive({
    strDate: minMonth(todayKST(), 3),
    endDate: addMonth(todayKST(), 1),
    itemTypeCd: '',
    itemName: '',
    itemCd: '',
    testNo: '',
    customerName: '',
    defectTypeCd: '',
    defectGb: '',

})
// 불량구분에 따른 불량유형
const defectTypeCds = computed(() => {
    return allDefectTypeList.value.filter(
        row => row.itemTypeCd === form.itemTypeCd
    )
})

const handleDateChange = () =>{ }


const selectRowClick = (row) =>{
    let title = '불량상세'

    if(isEmpty(row)){
        title = '불량등록'
    }

    dialog.open(QcDefectDetailReg, {
        props: {
            header: title,
            modal: true,
            draggable: false,
            style: {
                width: '95vw',
                maxWidth: '1500px'
            },
            breakpoints: {
                '1199px': '95vw',
                '575px': '98vw'
            }
        },
        data: {
            qcDefectId: row?.qcDefectId ?? null
        },
        onClose: (options) => {
            if (options?.data?.saved) {
                srhList()
            }
        }
    })

}

const srhList = async () => {
    loading.value = true;

    try{

        const param = {
            ...form
        }

        qcDefectDetailList.value = await ApiQc.getQcDefectList(param);

    }catch(err){
        handleApiError(err);
    }finally{
        loading.value = false;
    }
}

onMounted(async () => {
    itemTypeCds.value = (await ApiCommon.getCodeList('ITEM_TYPE_CD'))
                        .filter(i => ['M1', 'M2','M3', 'M6', 'M0'].includes(i.code));

    defectGbs.value = await ApiCommon.getCodeList('DEFECT_DETAIL_GB')
    allDefectTypeList.value = await ApiQc.getDefectTCodeList()

    srhList()
})



// ============================
// 엑셀 다운로드
// ============================
const downloadExcel = async (type) => {

    console.log('selectItem.value', selectItem.value)

    if(isEmpty(selectItem.value.qcDefectId)){
        vWarning('불량내역 저장 후에 다운로드가 가능합니다.')
        return
    }

    // TODO : 일일품질이슈 엑셀 API 연결
    try {
        const params = {
            qcDefectId: selectItem.value.qcDefectId,
            type: type,
        }

        const data = await ApiQc.defectDetailDownloadExcel(params)

        const blob = new Blob([data], {
            type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'
        })

        const url = window.URL.createObjectURL(blob)
        const a = document.createElement('a')
        a.href = url
        a.download = type === 'D'? '일일품질이슈.xlsx': 'SCAR 시험일지.xlsx';
        document.body.appendChild(a)
        a.click()
        document.body.removeChild(a)
        window.URL.revokeObjectURL(url)
    } catch(err) {
        handleApiError(err)
    }
}



const resetSearch = () => {
    form.areaCd = ''
    form.retestYn = ''
    form.itemTypeCd = ''
    form.itemName = ''
    form.itemCd = ''
    form.testNo = ''
    form.passState = ''

    srhList()
}

const home = ref({
    icon: 'pi pi-home'
});

const items = ref([
    { label: '품질관리' },
    { label: '품질검사' },
    { label: '불량내역' },
]);


</script>



<style scoped>

::v-deep(.my-table .p-datatable-thead > tr > th) {

  background-color: #BCAAA4;

  color: white;

  font-size: 14px;

  text-align: center;

  font-family: monaco, Consolas;

}

::v-deep(.break-words) {

  white-space: normal;

  word-break: break-word;

  overflow-wrap: anywhere;

  text-decoration: underline;

  cursor: pointer;

}

.clickable-cell {

  cursor: pointer;

  padding: 0.25rem 0;

  text-decoration: underline;

  text-align: left;

}



.action-link {

  cursor: pointer;

  font-weight: 700;

  text-decoration: underline;

}



.action-register {

  color: red;

}



.action-edit {

  color: blue;

}



::v-deep(.excel-copy-table .p-datatable-tbody > tr > td) {

  user-select: none;

}



::v-deep(.excel-copy-table .p-datatable-tbody > tr > td.excel-selected) {

  background-color: #dbeafe !important;

  outline: 1px solid #60a5fa;

  outline-offset: -1px;

}

</style>
