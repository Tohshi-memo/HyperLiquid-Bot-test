# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T12:07:47.138246+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0152` n `13`; crypto_alt avg `-0.0103` n `240`; crypto_major avg `-0.017` n `8`; equity avg `0.0184` n `206`; fx avg `0.0016` n `6`; index avg `0.0012` n `27`; metal avg `0.0011` n `21`; unknown avg `0.7629` n `1331`
- 1h: commodity avg `0.0167` n `13`; crypto_alt avg `0.0299` n `240`; crypto_major avg `0.1109` n `8`; equity avg `0.0726` n `206`; fx avg `0.0003` n `6`; index avg `0.0014` n `27`; metal avg `0.0039` n `21`; unknown avg `1.025` n `1331`
- 4h: commodity avg `0.0006` n `13`; crypto_alt avg `0.239` n `240`; crypto_major avg `0.2345` n `8`; equity avg `0.0012` n `206`; fx avg `0.0093` n `6`; index avg `0.0115` n `27`; metal avg `0.0044` n `21`; unknown avg `4.0011` n `1329`
- 24h: commodity avg `-0.046` n `13`; crypto_alt avg `0.2227` n `240`; crypto_major avg `0.4782` n `8`; equity avg `0.4928` n `203`; fx avg `-0.0099` n `6`; index avg `0.0164` n `27`; metal avg `0.0558` n `21`; unknown avg `155.0371` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
