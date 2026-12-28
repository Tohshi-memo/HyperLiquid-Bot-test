# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T07:52:32.246382+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.46` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `-1.5702` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.5573` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.0054` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.1951` n `13`; crypto_alt avg `-0.3927` n `240`; crypto_major avg `-0.1735` n `8`; equity avg `-0.2395` n `206`; fx avg `0.0122` n `6`; index avg `-0.0299` n `27`; metal avg `-0.0801` n `21`; unknown avg `2.3197` n `1378`
- 1h: commodity avg `0.1514` n `13`; crypto_alt avg `-1.1785` n `240`; crypto_major avg `-1.0806` n `8`; equity avg `-0.9195` n `206`; fx avg `0.0423` n `6`; index avg `-0.0752` n `27`; metal avg `-0.2866` n `21`; unknown avg `2.2683` n `1352`
- 4h: commodity avg `0.1321` n `13`; crypto_alt avg `-1.6441` n `240`; crypto_major avg `-1.6843` n `8`; equity avg `-1.8096` n `206`; fx avg `0.0754` n `6`; index avg `-0.127` n `27`; metal avg `-0.1141` n `21`; unknown avg `0.3265` n `1298`
- 24h: commodity avg `-0.2232` n `13`; crypto_alt avg `-3.8172` n `240`; crypto_major avg `-3.2191` n `8`; equity avg `-2.6072` n `206`; fx avg `0.0983` n `6`; index avg `-0.1992` n `27`; metal avg `-0.501` n `21`; unknown avg `340.7013` n `1099`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1111`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1055`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
