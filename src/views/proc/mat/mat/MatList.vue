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
                <Select v-model="form.areaCd" :options="areaCds"
                   optionLabel="codeNm"
                   optionValue="code"
                   style="width: 120px"
                />
                <label for="on_label">구역</label>
            </FloatLabel>
            <FloatLabel variant="on">
                <InputText id="on_label1" v-model="form.clientName" />
                <label for="on_label1">납품처명</label>
            </FloatLabel>
            <FloatLabel variant="on">
                <InputText id="on_label" v-model="form.itemName" />
                <label for="on_label">품목명</label>
            </FloatLabel>
            <FloatLabel variant="on">
                <InputText id="on_label1" v-model="form.itemCd" />
                <label for="on_label1">품목코드</label>
            </FloatLabel>
            <FloatLabel variant="on">
                <Select v-model="form.procStatus" :options="procStatuss"
                   optionLabel="codeNm"
                   optionValue="code"
                style="width: 100px"
                />
                <label for="on_label">제조상태</label>
            </FloatLabel>
            <Button label="검색" icon="pi pi-search" type="submit" class="bg-blue-500 text-white hover:bg-blue-600" />
            <Button label="초기화" icon="pi pi-refresh" severity="secondary" type="button" @click="resetSearch" />
            </div>
        </template>
    </Toolbar>
</form>
<div class="flex items-center justify-end gap-2 mb-2">
    <Button label="엑셀" icon="pi pi-file-excel" severity="success" @click="downloadExcel"></Button>
</div>
<div>
    <DataTable
        ref="dt"
        v-model="first"
        :value="matList"
        paginator :rows="20"
        :loading ="loading"
        :rowsPerPageOptions="[20,30,40]"
        scrollHeight="700px"
        scrollable
        showGridlines
        tableStyle="w-full; table-layout: fixed;"
        class="my-table"
        >
        <Column header="No" headerStyle="width:30px; min-width:40px; text-align:center" bodyStyle="text-align:center">
            <template #body="slotProps">
                {{ slotProps.index + 1 + first }}
            </template>
        </Column>
        <Column field="areaName"          header="구역"       :style="{ width: '80px', textAlign: 'center'}" ></Column>
        <Column field="procOrderDate"   header="제조지시일"  :style="{ width: '110px', textAlign: 'center'}" >
            <template #body="slotProps">
                <div @click="selectRowClick(slotProps.data)" class="clickable-cell" style="text-decoration: underline; cursor: pointer;">
                    {{ slotProps.data.procOrderDate }}
                </div>
            </template>
        </Column>
        <Column field="poNo"        header="PO NO"    :style="{ width: '120px', textAlign: 'center'}" ></Column>
        <Column field="makeNo"      header="제조번호"  :style="{ width: '150px', textAlign: 'center'}" />
        <Column field="itemCd"      header="품목코드"  :style="{ width: '110px', textAlign: 'center'}" />
        <Column field="itemName"    header="품목명"    :style="{ width: '380px'}" bodyClass="break-words"  ></Column>
        <Column field="clientName"  header="납품처명"  :style="{ width: '200px'}" />
        <Column field="orderQty"    header="지시수량"   :style="{ width: '100px', textAlign: 'right'}">
            <template #body="slotProps">{{ Number(slotProps.data.orderQty).toLocaleString() }}</template>
        </Column>
        <Column field="procStatusName"   header="제조상태"   :style="{ width: '80px', textAlign: 'center'}" >
             <template #body="slotProps">
                <span
                    class="font-semibold"
                    :style="{
                        color: slotProps.data.procStatus === '00' ? '#64748b'
                            : slotProps.data.procStatus === '21' ? '#2563eb'
                            : slotProps.data.procStatus === '22' ? '#16a34a'
                            : slotProps.data.procStatus === '99' ? '#dc2626'
                            : '#64748b'
                    }"
                >
                    {{ slotProps.data.procStatus === '00' ? '작업지시'
                        : slotProps.data.procStatus === '21' ? '제조중'
                        : slotProps.data.procStatus === '22' ? '제조완료'
                        : slotProps.data.procStatus === '99' ? '작업취소'
                        : '작업지시' }}
                </span>
            </template>
        </Column>
        <Column field="batchStatusName"  header="배치상태"   :style="{ width: '80px', textAlign: 'center'}" />
    </DataTable>
</div>
</template>

<script setup>
import { ApiCommon } from '@/api/apiCommon';
import { ApiProc } from '@/api/apiProc';
import DateRangePicker from '@/components/DateRangePicker.vue';
import { useAlertStore } from '@/stores/alert';
import { todayKST } from '@/util/common';
import { handleApiError } from '@/util/errorHandler.js';
import { exportToExcel } from '@/util/exportToExcel';
import { useDialog } from 'primevue';
import { onMounted, reactive, ref } from 'vue';
import MatRegPop from './MatRegPop.vue';

const first = ref(0)
const { vWarning} = useAlertStore()
const loading = ref(false)
const dialog = useDialog()
const dt = ref(null);
const matList = ref([])
const procStatuss = ref([])
const areaCds = ref([])
const form = reactive({
  strDate:  todayKST(),
  endDate: todayKST(),
  areaCd: '',
  clientName: '',
  itemCd: '',
  itemName: '',
  procStatus: '',

  procCd : 'PRC002',
})

const handleDateChange = () =>{}

const selectRowClick = (row) =>{
    //console.log('row',  row)
    // if (row.batchStatus !== '12') {
    //     vWarning('칭량이 완료된 건만 제조작업이 가능합니다.')
    //     return
    // }

    dialog.open(MatRegPop, {
        props:{
            header: '제조지시 및 기록서',
            modal: true,
            maximizable: true,
            draggable: true,
            style: {
                width: '90vw',          // 🔹 팝업 가로 폭
                maxWidth: '2000px',
                height: '900px',
                overflow: 'hidden'
            },
            pt: {
                root: { style: { overflow: 'hidden' } },
                content: { style: { overflow: 'hidden' } }
            },
        },
        data: {
            workBatchId: row.workBatchId,
            workProcId: row.workProcId,
            itemCd : row.itemCd,
            procStatus: row.procStatus,
        },
        onClose:(event) => {
            if(event){
                srhList()
            }
        },
    })
}

// form
const srhList = async () =>{
    loading.value =true

    try{
        const params = {
            ...form
        }
        // api
        matList.value = await ApiProc.getProcList(params);
    }catch(err){
        handleApiError(err)
    }finally{
        loading.value =false
    }
}

onMounted( async () => {
    areaCds.value = await ApiCommon.getCodeList('area')
    procStatuss.value = await ApiCommon.getCodeList('PROC_STATUS')
    const want = ["00", "21", "22", "99"];
    procStatuss.value = [
        { code: 'ALL', codeNm: '전체' },
        ...procStatuss.value
        .filter(v => want.includes(v.code))
        .map(v => ({
            ...v,
            codeNm: v.code === "21" ? "제조중" : v.codeNm
        }))
    ]
})

const resetSearch = () =>{
    form.strDate =  todayKST()
    form.endDate =  todayKST()
    form.areaCd = ''
    form.clientName = ''
    form.itemCd = ''
    form.itemName = ''
    form.procStatus = ''

    form.procCd = 'PRC002',
    srhList()
}

const home = ref({
    icon: 'pi pi-home'
});
const items = ref([
    { label: '공정관리' },
    { label: '제조' },
    { label: '제조목록' },
]);

const downloadExcel = () =>{
  const cols = dt.value?.columns ?? [];

  if (!cols.length) {
    console.warn("No Columns Found");
    return;
  }
  exportToExcel(matList.value, "제조 리스트", cols);
}


</script>

<style scoped>
::v-deep(.my-table .p-datatable-thead > tr > th) {
  background-color: #BCAAA4;
  color: white;
  font-size: 14px;
  text-align: center;
  font-family: monaco, Consolas;
  padding: 8px;
}
::v-deep(.break-words) {
  white-space: normal;
  word-break: break-word;
  overflow-wrap: anywhere;
  /* text-decoration: underline;
  cursor: pointer; */
}
/* 데이터 셀 좌우 여백 축소 */
:deep(.my-table .p-datatable-tbody > tr > td) {
    padding-left: 2px;
    padding-right: 2px;
}

/* 헤더 셀 좌우 여백 축소 */
:deep(.my-table .p-datatable-thead > tr > th) {
    padding-left: 2px;
    padding-right: 2px;
}
</style>
