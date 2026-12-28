# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T03:07:53.273416+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.67` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.1632` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0811` n `13`; crypto_alt avg `-0.0514` n `240`; crypto_major avg `-0.0412` n `8`; equity avg `0.0117` n `206`; fx avg `0.0199` n `6`; index avg `0.0049` n `27`; metal avg `-0.0049` n `21`; unknown avg `-0.1453` n `1350`
- 1h: commodity avg `0.1327` n `13`; crypto_alt avg `-0.4345` n `240`; crypto_major avg `-0.4149` n `8`; equity avg `0.1488` n `206`; fx avg `-0.0246` n `6`; index avg `0.028` n `27`; metal avg `-0.1119` n `21`; unknown avg `4.9844` n `1341`
- 4h: commodity avg `-0.065` n `13`; crypto_alt avg `-1.1925` n `240`; crypto_major avg `-1.245` n `8`; equity avg `-0.7894` n `206`; fx avg `0.0037` n `6`; index avg `-0.0818` n `27`; metal avg `-0.3749` n `21`; unknown avg `1.7639` n `1315`
- 24h: commodity avg `-0.3664` n `13`; crypto_alt avg `-1.9632` n `240`; crypto_major avg `-1.2217` n `8`; equity avg `-0.6877` n `206`; fx avg `0.0253` n `6`; index avg `-0.0654` n `27`; metal avg `-0.3599` n `21`; unknown avg `173.9713` n `993`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1411`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1303`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
