<script lang="ts">
	import MapCard from '../MapCard.svelte';

	const groups = [
		{
			label: 'Closely Divided',
			showOnCard: true,
			showInModal: false,
			routes: [
				{
					route: '/app/usa/ak_lower/2022/blank',
					label: 'Alaska'
				},
				{
					route: '/app/usa/ga_lower/2022/blank',
					label: 'Georgia'
				},
				{
					route: '/app/usa/oh_lower/2023272/blank',
					label: 'Ohio'
				},
				{
					route: '/app/usa/in_lower/2022/blank',
					label: 'Indiana'
				}
			]
		},
		{
			label: 'Competitive in 2028',
			showOnCard: true,
			showInModal: false,
			routes: [
				{
					label: 'Georgia',
					route: '/app/usa/ga_lower/2022/blank'
				},
				{
					label: 'Michigan',
					route: '/app/usa/mi_lower/2024060/blank'
				},
				{
					label: 'North Carolina',
					route: '/app/usa/nc_lower/2023298/blank'
				},
				{
					label: 'Pennsylvania',
					route: '/app/usa/pa_lower/2022/blank'
				},
				{
					label: 'Texas',
					route: '/app/usa/tx_lower/2022/blank'
				},
				{
					label: 'Wisconsin',
					route: '/app/usa/wi_lower/2024050/blank'
				}
			]
		},
		{
			label: 'Elections in 2027',
			showOnCard: true,
			showInModal: false,
			routes: [
				{
					label: 'Louisiana',
					route: '/app/usa/la_lower/2023/blank'
				},
				{
					label: 'Mississippi',
					route: '/app/usa/ms_lower/2025035/blank'
				},
				{
					label: 'New Jersey',
					route: '/app/usa/nj_lower/2023/blank'
				},
				{
					label: 'Virginia',
					route: '/app/usa/va_lower/2023/blank'
				}
			]
		},
		{
			label: undefined,
			showOnCard: false,
			showInModal: true,
			routes: [
				{
					route: '/app/usa/al_lower/2022/blank',
					label: 'Alabama 2022'
				},
				{
					route: '/app/usa/ak_lower/2022/blank',
					label: 'Alaska 2022'
				},
				{
					route: '/app/usa/az_lower/2022/blank',
					label: 'Arizona 2022'
				},
				{
					route: '/app/usa/ar_lower/2022/blank',
					label: 'Arkansas 2022'
				},
				{
					route: '/app/usa/ca_lower/2022/blank',
					label: 'California 2022'
				},
				{
					route: '/app/usa/co_lower/2022/blank',
					label: 'Colorado 2022'
				},
				{
					route: '/app/usa/ct_lower/2022/blank',
					label: 'Connecticut 2022'
				},
				{
					route: '/app/usa/de_lower/2022/blank',
					label: 'Delaware 2022'
				},
				{
					route: '/app/usa/fl_lower/2022/blank',
					label: 'Florida 2022'
				},
				{
					route: '/app/usa/ga_lower/2023363/blank',
					label: 'Georgia 2024'
				},
				{
					route: '/app/usa/ga_lower/2022/blank',
					label: 'Georgia 2022, 2028-2030'
				},
				{
					route: '/app/usa/hi_lower/2022/blank',
					label: 'Hawaii 2022'
				},
				{
					route: '/app/usa/id_lower/2022/blank',
					label: 'Idaho 2022'
				},
				{
					route: '/app/usa/il_lower/2022/blank',
					label: 'Illinois 2022'
				},
				{
					route: '/app/usa/in_lower/2022/blank',
					label: 'Indiana 2022'
				},
				{
					route: '/app/usa/ia_lower/2022/blank',
					label: 'Iowa 2022'
				},
				{
					route: '/app/usa/ks_lower/2022/blank',
					label: 'Kansas 2022'
				},
				{
					route: '/app/usa/ky_lower/2022/blank',
					label: 'Kentucky 2022'
				},
				{
					route: '/app/usa/la_lower/2023/blank',
					label: 'Louisiana 2023'
				},
				{
					route: '/app/usa/me_lower/2022/blank',
					label: 'Maine 2022'
				},
				{
					route: '/app/usa/md_lower/2022/blank',
					label: 'Maryland 2022'
				},
				{
					route: '/app/usa/ma_lower/2022/blank',
					label: 'Massachusetts 2022'
				},
				{
					route: '/app/usa/mi_lower/2024060/blank',
					label: 'Michigan 2024'
				},
				{
					route: '/app/usa/mi_lower/2022/blank',
					label: 'Michigan 2022'
				},
				{
					route: '/app/usa/mn_lower/2022/blank',
					label: 'Minnesota 2022'
				},
				{
					route: '/app/usa/ms_lower/2025035/blank',
					label: 'Mississippi 2025'
				},
				{
					route: '/app/usa/ms_lower/2023/blank',
					label: 'Mississippi 2023'
				},
				{
					route: '/app/usa/mo_lower/2022/blank',
					label: 'Missouri 2022'
				},
				{
					route: '/app/usa/mt_lower/2023044/blank',
					label: 'Montana 2024'
				},
				{
					route: '/app/usa/mt_lower/2022/blank',
					label: 'Montana 2022'
				},
				{
					route: '/app/usa/nv_lower/2022/blank',
					label: 'Nevada 2022'
				},
				{
					route: '/app/usa/nh_lower/2022/blank',
					label: 'New Hampshire 2022'
				},
				{
					route: '/app/usa/nj_lower/2023/blank',
					label: 'New Jersey 2023'
				},
				{
					route: '/app/usa/nm_lower/2022/blank',
					label: 'New Mexico 2022'
				},
				{
					route: '/app/usa/ny_lower/2023114/blank',
					label: 'New York 2024'
				},
				{
					route: '/app/usa/ny_lower/2022/blank',
					label: 'New York 2022'
				},
				{
					route: '/app/usa/nc_lower/2023298/blank',
					label: 'North Carolina 2024'
				},
				{
					route: '/app/usa/nc_lower/2022/blank',
					label: 'North Carolina 2022'
				},
				{
					route: '/app/usa/nd_lower/2024009/blank',
					label: 'North Dakota 2024'
				},
				{
					route: '/app/usa/nd_lower/2022/blank',
					label: 'North Dakota 2022'
				},
				{
					route: '/app/usa/oh_lower/2023272/blank',
					label: 'Ohio 2024'
				},
				{
					route: '/app/usa/oh_lower/2022/blank',
					label: 'Ohio 2022'
				},
				{
					route: '/app/usa/ok_lower/2022/blank',
					label: 'Oklahoma 2022'
				},
				{
					route: '/app/usa/or_lower/2022/blank',
					label: 'Oregon 2022'
				},
				{
					route: '/app/usa/pa_lower/2022/blank',
					label: 'Pennsylvania 2022'
				},
				{
					route: '/app/usa/ri_lower/2022/blank',
					label: 'Rhode Island 2022'
				},
				{
					route: '/app/usa/sc_lower/2024001/blank',
					label: 'South Carolina 2024'
				},
				{
					route: '/app/usa/sc_lower/2022/blank',
					label: 'South Carolina 2022'
				},
				{
					route: '/app/usa/sd_lower/2022/blank',
					label: 'South Dakota 2022'
				},
				{
					route: '/app/usa/tn_lower/2022/blank',
					label: 'Tennessee 2022'
				},
				{
					route: '/app/usa/tx_lower/2022/blank',
					label: 'Texas 2022'
				},
				{
					route: '/app/usa/ut_lower/2022/blank',
					label: 'Utah 2022'
				},
				{
					route: '/app/usa/vt_lower/2022/blank',
					label: 'Vermont 2022'
				},
				{
					route: '/app/usa/va_lower/2023/blank',
					label: 'Virginia 2023'
				},
				{
					route: '/app/usa/wa_lower/2024074/blank',
					label: 'Washington 2024'
				},
				{
					route: '/app/usa/wa_lower/2022/blank',
					label: 'Washington 2022'
				},
				{
					route: '/app/usa/wv_lower/2022/blank',
					label: 'West Virginia 2022'
				},
				{
					route: '/app/usa/wi_lower/2024050/blank',
					label: 'Wisconsin 2024'
				},
				{
					route: '/app/usa/wi_lower/2022/blank',
					label: 'Wisconsin 2022'
				},
				{
					route: '/app/usa/wy_lower/2022/blank',
					label: 'Wyoming 2022'
				}
			]
		}
	];

	const attribution = [
		{
			label: 'California State Capitol by Earthquakesurprise',
			route: 'https://commons.wikimedia.org/wiki/File:CA_State_Capitol.png'
		},
		{
			label: 'Massachusetts State House by Daderot',
			route:
				'https://commons.wikimedia.org/wiki/File:Massachusetts_State_House_-_Boston,_MA_-_DSC05485.JPG'
		},
		{
			label: 'Wisconsin State Capitol by ORDSpotter41',
			route:
				'https://commons.wikimedia.org/wiki/File:Wisconsin_State_Capitol_Building_with_Forward_Statue.jpg'
		},
		{
			label: 'Oklahoma State Capitol by Oklahoma Legislative Services Bureau',
			route: 'https://commons.wikimedia.org/wiki/File:Oklahoma_State_Capitol_2024.jpg'
		}
	];
</script>

<MapCard name="USA State Houses" bg="usa_states" {groups} {attribution} full />
