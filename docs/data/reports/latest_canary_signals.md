# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T23:22:25.987613+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.6599` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.657` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.0676` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0078` n `13`; crypto_alt avg `-0.813` n `240`; crypto_major avg `-0.7302` n `8`; equity avg `-0.2661` n `168`; fx avg `-0.0062` n `6`; index avg `-0.0351` n `27`; metal avg `-0.0347` n `21`; unknown avg `0.3429` n `1229`
- 1h: commodity avg `-0.0181` n `13`; crypto_alt avg `-1.1573` n `240`; crypto_major avg `-1.1333` n `8`; equity avg `-0.514` n `168`; fx avg `-0.0072` n `6`; index avg `-0.0657` n `27`; metal avg `-0.0665` n `21`; unknown avg `42.1819` n `1191`
- 4h: commodity avg `-0.0754` n `13`; crypto_alt avg `-1.303` n `240`; crypto_major avg `-1.7647` n `8`; equity avg `-1.0455` n `168`; fx avg `0.0074` n `6`; index avg `-0.1077` n `27`; metal avg `-0.1048` n `21`; unknown avg `184.1559` n `1105`
- 24h: commodity avg `0.2129` n `13`; crypto_alt avg `-1.0397` n `240`; crypto_major avg `-1.7768` n `8`; equity avg `-0.2224` n `168`; fx avg `-0.0789` n `6`; index avg `-0.0774` n `27`; metal avg `0.73` n `21`; unknown avg `226.3458` n `994`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0554`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0553`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0542`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0491`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0438`, n `668`, weak_sample_signal
